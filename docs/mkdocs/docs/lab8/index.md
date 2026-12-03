# :material-flask: Lab 8: Eigene Images automatisch bauen

Zur Erinnerung: Bisher haben wir Images wie folgt gebaut:

Irgendwo auf der Festplatte des Servers haben wir ein `Dockerfile` angelegt und dieses per `docker build .` zu einem Image zusammengebaut. Ein solches Image könnte man mit `docker push <id>` in den Docker-Hub kopieren. Doch so flüchtig soll unser Produktivsystem nicht aufgebaut werden. In diesem Lab soll einmal systematisch eine Automation eingerichtet werden.

Voraussetzung um die Anleitung nachzuvollziehen, ist ein Account bei Docker und einer bei GitHub (letzteren dürften die meisten Admins und Entwickler haben). Hier geht es zum Anlegen der Accounts:

- [Account bei GitHub anlegen](https://github.com/join?ref_cta=Sign+up&ref_loc=header+logged+out&ref_page=%2F&source=header-home)
- [Account bei Docker anlegen](https://hub.docker.com/signup)

## 1. Das Repo für den Code

Als simples Beispiel soll ein Container mit der Open-Source-Dokumentationssoftware "MkDocs" gebaut werden. In diesen Container sollen die Inhalte der Dokumentation (die ebenfalls im Repository liegen) eingebacken werden. Der fertige Container soll also ohne Volumes einfach laufen und die komplette Doku ausliefern. Mit jedem Push ins Repo soll ein aktuelles Image erzeugt werden.

Die Reise beginnt bei einem GitHub-Repository für den Code. Legen Sie ein solches an: [https://github.com/new](https://github.com/new)
Das Repo darf grundsätzlich `public` oder `private` sein. Für das Beispiel nehmen Sie zunächst ein öffentliches Repo.

![ ](newrepo.png)

Das Repo für dieses Beispiel heißt `demo-docs`. Wenn Sie es anders nennen, müssen Sie später ggf. den Namen ändern.

## 1.2 Das Dockerfile

Dieses Lab soll auch die Denkweise veranschaulichen, wie man an das Bauen eines Images herangeht:

- Gibt es ein MkDocs-Image (am besten der Entwickler) -> nein
- Gibt es Drittanbieter-Images -> eher nein

Also muss ein eigenes Image her. Dazu lohnt ein Blick in die [Doku von MkDocs](https://www.mkdocs.org/#installing-mkdocs). Was dort steht, muss als Rezept in ein Dockerfile gelangen:

```
pip install --upgrade pip
pip install mkdocs
mkdocs serve
```

MkDocs läuft also mit Python und kommt mit dem Python-Paketmanager Pip auf eine Maschine. Als Basis-Image sollten wir uns nach Python umsehen. Die gute Nachricht: Es gibt ein offizielles Image und auch eins auf Alpine-Basis. Damit können wir ein `Dockerfile` im Repo anlegen:

```Dockerfile
FROM python:3-alpine
RUN pip install --upgrade pip && pip install mkdocs
EXPOSE 8080
CMD ["mkdocs", "serve"]
```

Was jetzt folgt, ist Versuch und Irrtum. Versuchen wir, dieses Dockerfile zu bauen:

```
docker build .
```

Während Docker baut (etwa 3 Minuten) ist es Zeit für einen Kaffee.

!!! note "Schichten sparen"
Während das läuft, eine Anmerkung zum `&&`. Damit kann ich unter Linux zwei Befehle aneinander kleben. Ich könnte auch für jeden Befehl eine Zeile mit `RUN` ins Dockerfile schreiben. Docker erzeugt aber für jede Zeile eine Schicht. Das sollte ich vermeiden, wo ich nur kann. Man könnte auch überlegen, das `apk add` in die Zeile zu setzen. Das spart beim Bauen später Zeit und beim Herunterladen ebenso.

Docker hat unterdessen gebaut und ein Image erzeugt, das man mal starten könnte.

```
docker run -p 8080:8080 <id>
```

Der Container fährt hoch, stürzt aber sofort ab. Ab jetzt ist MkDocs aber lauffähig, es fehlt: der Inhalt.

Die Doku soll ja direkt im Repo liegen – dafür schaffen wir im Repo den Ordner `mkdocs`. Zunächst hätte MkDocs gern eine YAML-Datei mit Metadaten. Legen Sie die `mkdocs/mkdocs.yml` an:

```yaml
site_name: Test-Doku
dev_addr: "0.0.0.0:8080"
site_author: "Ihr Name"

markdown_extensions:
  - attr_list
  - admonition
nav:
  - Willkommen: index.md
```

Außerdem brauchen Sie einen weiteren Unterordner `docs` (eine Vorgabe von MkDocs) und darin eine `index.md` mit etwas Markdown-Text:

```
# Test

Das ist Markdown

* Test
* Test
```

Die Struktur des Repos sieht jetzt so aus:

```
Dockerfile
mkdocs
  mkdocs.yml
  docs
    index.md
```

Der ganze Ordner `mkdocs` soll beim Bau in den Container kopiert werden. Achtung: Das ist kein Volume! Der Ordner wird einmalig beim Bau kopiert, nicht zur Laufzeit.

```
FROM python:3-alpine
RUN apk add build-base
COPY ./mkdocs/ /mkdocs/
WORKDIR /mkdocs/
RUN pip install --upgrade pip && pip install mkdocs
EXPOSE 8080
CMD ["mkdocs", "serve"]
```

## 3. Die Automation

Zwei Registries bieten sich an: Die öffentliche Registry im Docker-Hub und die Paket-Registry von GitHub. Letztere ist schnell in Betrieb genommen. Klicken Sie im Repo auf "Packages" und wählen Sie dort "Docker":

![ ](empty.png)

GitHub bringt mit GitHub Actions eine mächtige CI/CD-Lösung mit. Sie reagiert z.B. auf Pushes ins Repo. Um sie einzurichten, erstellen Sie die Datei `.github/workflows/docker.yml`. Ersetzen Sie `jamct` durch Ihren GitHub-Benutzernamen (in Kleinbuchstaben) und passen Sie ggf. den Namen Ihres Repos an:

```yaml
name: Build docs

on:
  push:
    branches: [main]

permissions:
  contents: read
  packages: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          context: .
          file: Dockerfile
          push: true
          tags: ghcr.io/jamct/demo-docs/docs:latest
```

Ein paar Anmerkungen zum (groben) Verständnis: Die GitHub-Registry orientiert sich an den Repos. Innerhalb eines Repos kann es mehrere Images geben. Daher ist der Name des Containers auch länger: `ghcr.io/jamct/demo-docs/docs:latest`.

Innerhalb des Repos gibt es ein Token (`${{ secrets.GITHUB_TOKEN }}`), mit dem sich der Actions-Worker an der Registry anmeldet. Der Block `permissions` erlaubt diesem Token, Pakete zu schreiben. Steht Ihr Standard-Branch noch auf `master`, passen Sie die Zeile `branches` an.

Wenn Sie die Datei speichern, beginnt sofort die Action. Das dürfen Sie live verfolgen über den Reiter "Actions".

![ ](actions.png)

Danach sehen Sie das fertige Paket unter "1 package" im Reiter "Code".

Kopieren Sie den ganzen Pull-Befehl mit dem Namen heraus und fügen ihn im Server ein, zum Beispiel:

```
docker pull ghcr.io/jamct/demo-docs/docs:latest
```

Und anschließend

```
docker run -p 8080:8080 ghcr.io/jamct/demo-docs/docs:latest
```

Port 80 gehört seit Lab 5 Traefik. Deshalb läuft dieser Test an Port 8080: Öffnen Sie `http://00.liefer.it:8080` (mit Ihrer Teilnehmernummer). Wie Sie die Doku sauber hinter Traefik veröffentlichen, zeigt Abschnitt 5.

![ ](ready.png)

## 3.1.1 Private Registries

Ein Hinweis, wenn Sie eine private Registry nutzen wollen (zum Beispiel die von GitHub): Zum Anmelden sollten Sie nicht Ihr Kennwort, sondern ein Token nehmen. Das generieren Sie unter der Adresse

[https://github.com/settings/tokens](https://github.com/settings/tokens)

Bei einem klassischen Token angehakt sein müssen die Punkte `repo` und `read:packages`:

![ ](token.png)

Anmelden an einer Registry können Sie sich mit:

```
docker login ghcr.io
Username: <Username>
Password: <das Token>
```

## 3.2 Image im Docker-Hub

(diesen Abschnitt empfehlen wir für das Selbststudium, das Prinzip ist sehr ähnlich):

- Melden Sie sich im Docker-Hub an
- Erstellen Sie mit "Create Repository" ein Repo und geben ihm einen Namen
- Erzeugen Sie ein Personal Access Token unter https://app.docker.com/settings/personal-access-tokens
- Wechseln Sie zu GitHub und im Repo auf "Settings", dort auf "Secrets and variables" > "Actions". Legen Sie das Secret `DOCKER_TOKEN` an und kopieren Sie das Token aus dem Docker-Hub hier hinein.

- Öffnen Sie die YAML-Datei `.github/workflows/docker.yml` und ergänzen Sie eine Anmeldung am Docker-Hub. Die Action kann dann in einem Rutsch in beide Registries pushen:

```yaml
name: Build docs

on:
  push:
    branches: [main]

permissions:
  contents: read
  packages: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      # neu: Anmeldung am Hub
      - uses: docker/login-action@v3
        with:
          username: jamct
          password: ${{ secrets.DOCKER_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          context: .
          file: Dockerfile
          push: true
          tags: |
            ghcr.io/jamct/demo-docs/docs:latest
            jamct/mkdocs:latest
```

Die Action läuft sofort an und pusht in den Hub.

# 4. Entwickeln mit Automationen im Alltag

Auf der eigenen Maschine zu entwickeln, macht Spaß. Einer der Vorteile von Docker: Ich kann mir eine Entwicklungsumgebung zum Mitnehmen bauen. Dafür legt man sich eine `docker-compose-dev.yml` ins Repo:

```yaml
services:
  docs:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - 8080:8080
    volumes:
      - ./mkdocs/:/mkdocs
```

Diese Datei baut das Image bei der Ausführung und hängt den "Code", also die Doku als Volume ein (ein Volume überschreibt den Inhalt, der dort schon liegt). Als Entwickler kann man dieses Setup lokal hochfahren, die Doku schreiben und das Ergebnis direkt betrachten. Ist man zufrieden, pusht man den Code zu GitHub und der Container wird mit Änderungen gebaut (auch diese Doku zum Workshop wurde so entwickelt).

Zum Hochfahren:

```
docker compose -f docker-compose-dev.yml up
```

!!! warning "Sicherheitstipp für Entwicklermaschinen"
Wer im Unternehmensnetz Docker auf der eigenen Maschine laufen lässt und solche Entwicklungsumgebungen hochfährt, veröffentlicht sie auch auf der Netzwerkkarte des PCs. Sie ist also ggf. im Unternehmensnetz sichtbar (wenn keine Firewall auf der Maschine dazwischengeht). Das kann nützlich sein, um Kollegen in einem Meeting die Ergebnisse live vorzuführen.

    Wenn man zum Experimentieren mit produktiven Daten arbeitet, sollte man den Zugriff aber auf das Loopback-Interface einschränken. Das geht mit:

    ```
     - 127.0.0.1:80:8080
    ```

# 5. Das eigene Image automatisch ausrollen

Jetzt fügen sich die Teile zusammen: Die GitHub Action baut bei jedem Push ein neues Image, Traefik aus Lab 5 veröffentlicht es, und WUD aus Lab 6 holt die neue Version auf den Server.

Ihr Image trägt immer den Tag `latest`. Eine Versionsnummer, die WUD in die Compose-Datei schreiben könnte, gibt es also nicht. Für diesen Fall ergänzen Sie bei WUD einen dritten Trigger vom Typ `docker`. Er lädt das neue Image und erzeugt den Container damit neu, ohne eine Datei anzufassen:

```yaml
      # Trigger "latest": aktualisiert Container mit gleichbleibendem Tag
      - WUD_TRIGGER_DOCKER_LATEST_INCLUDEBYDEFAULT=false
      - WUD_TRIGGER_DOCKER_LATEST_PRUNE=true
```

Nach `docker compose up -d` im Ordner von WUD legen Sie für Ihre Doku einen neuen Ordner an und darin diese `docker-compose.yml`:

```yaml
services:
  docs:
    image: ghcr.io/jamct/demo-docs/docs:latest
    restart: always
    networks:
      - proxy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.docs.rule=Host(`docs.00.liefer.it`)"
      - "traefik.http.routers.docs.entrypoints=websecure"
      - "traefik.http.services.docs.loadbalancer.server.port=8080"
      - "wud.watch.digest=true"
      - "wud.trigger.include=docker.latest"

networks:
  proxy:
    external: true
```

Mit `wud.watch.digest=true` vergleicht WUD die Prüfsumme des Images (bei ghcr.io ist das ohnehin voreingestellt, das Label macht es nur deutlich). Ändern Sie jetzt etwas an Ihrer Doku und pushen Sie: Die Action baut das Image, und spätestens beim nächsten Suchlauf von WUD (oder nach **Watch now**) läuft die neue Version auf dem Server. Vom Push bis zum Produktivsystem vergehen nur wenige Minuten, ohne dass Sie den Server anfassen.
