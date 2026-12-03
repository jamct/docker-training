# :material-flask: Lab 5: HTTP-Routing mit Traefik

Bisher haben wir die Server-Anwendungen alle nacheinander gestartet. Es darf ja immer nur ein Prozess Port 80 belegen. So kann man eine Maschine natürlich nicht effizient nutzen. Man braucht einen Router, der eingehenden (HTTP-)Verkehr entgegennimmt und an den richtigen Container weitergibt. Nur der Router lauscht an Port 80 – und an Port 443, weil er ganz nebenbei noch für TLS und Zertifikatsbeschaffung zuständig ist.

Ein solcher Router, der wahrhaft "Cloud-Native" ist und sich gut auf einem Docker-Host macht, ist Træfik (oder Traefik). Wie alle verwendeten Tools ist auch der Open-Source, es gibt auch eine Enterprise-Edition mit Supportvertrag.

## 1. Traefik einrichten

![ ](https://heise.cloudimg.io/width/900/q65.png-lossy-65.webp-lossy-65.foil1/_www-heise-de_/select/ct/2019/17/1565693316870479/contentimages/image-1564472350617001.jpg){: class="noprint"}

Für die Traefik-Einrichtung sollten Sie am besten ein eigenes Repository mit dem Compose-File anlegen. In die Compose-Datei kommen später noch weitere Werkzeuge für den Server, etwa WUD aus Lab 6 oder die Oberfläche Arcane aus Lab 7. Ins Repo kann man dann noch ein Bash-Script legen, das Docker installiert. Dann hat man einen Ordner mit allen Rezepten für einen neuen Docker-Server.

Zuerst braucht es ein eigenes Bridge-Netz (siehe Lab 4), in dem Traefik und alle Container hängen, die Traefik veröffentlichen soll. Es muss einmalig auf dem Docker-Host eingerichtet werden (auch das gehört in ein Installations-Skript):

```
docker network create proxy
```

Dann legen Sie einen Ordner `traefik` an und darin die Datei `docker-compose.yml`. Ersetzen Sie die Mailadresse durch Ihre:

```yaml
services:
  traefik:
    image: traefik:v3.7
    restart: always
    command:
      - --providers.docker=true
      - --providers.docker.exposedbydefault=false
      - --providers.docker.network=proxy
      - --entrypoints.web.address=:80
      - --entrypoints.web.http.redirections.entrypoint.to=websecure
      - --entrypoints.web.http.redirections.entrypoint.scheme=https
      - --entrypoints.websecure.address=:443
      - --entrypoints.websecure.http.tls.certresolver=le
      - --certificatesresolvers.le.acme.email=ihre-adresse@example.org
      - --certificatesresolvers.le.acme.storage=/letsencrypt/acme.json
      - --certificatesresolvers.le.acme.httpchallenge.entrypoint=web
      - --log.level=INFO
      - --accesslog=true
    ports:
      - 80:80
      - 443:443
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - letsencrypt:/letsencrypt
    networks:
      - proxy

# [...] Hier kommen später WUD, Arcane und andere Werkzeuge dazu

volumes:
  letsencrypt:

networks:
  proxy:
    external: true
```

Die gesamte Konfiguration steckt in den Zeilen unter `command`. Ändert man hier etwas, muss Traefik neu starten (und den HTTP-Router im Produktivsystem will man nicht ständig neu starten). Das ist aber selten nötig, denn alles, was die einzelnen Dienste betrifft, regeln die Dienste später selbst. Was die Zeilen bedeuten:

- `providers.docker` – Traefik schaut auf dem Docker-Host nach Containern. `exposedbydefault=false` sorgt dafür, dass nur Container veröffentlicht werden, die das ausdrücklich wollen. `network=proxy` sagt Traefik, über welches Netz es die Container erreicht.
- `entrypoints` – Traefik lauscht an Port 80 (`web`) und 443 (`websecure`). Alles, was über HTTP an Port 80 ankommt, leitet Traefik auf HTTPS um.
- `certificatesresolvers` – Traefik bestellt Zertifikate bei Let's Encrypt und tauscht sie automatisch aus (nie wieder Arbeit mit Zertifikaten). Weil der Resolver namens `le` beim Entrypoint `websecure` hinterlegt ist, bekommt jeder Dienst automatisch ein Zertifikat. Die Mailadresse landet nur bei Let's Encrypt, nicht im Zertifikat.
- Die Zertifikate speichert Traefik im Volume `letsencrypt`. Sie überleben also Neustarts.
- `log.level=INFO` und `accesslog=true` sorgen dafür, dass Traefik in `docker compose logs` erzählt, was es tut, und jede Anfrage protokolliert. Ohne diese Zeilen meldet Traefik nur Fehler und bleibt sonst stumm.

Auch das Netzwerk verdient einen Blick: Am Ende der Datei steht `external: true`. Docker-Compose soll das Netz also nicht selbst anlegen (und beim `docker compose down` auch nicht wieder löschen), sondern das vorhandene Netz `proxy` benutzen.

### Der Docker-Socket

Eine Zeile verdient einen genaueren Blick: Traefik bekommt das Volume `/var/run/docker.sock`. Das ist ein Unix-Socket. Um ihn zu verstehen, ist ein kleiner Exkurs nötig:

![ ](https://www.heise.de/select/ct/2019/6/1552302827309625/contentimages/jam.Docker.mbr_IG.jpg)

Die Docker-CLI und auch Docker-Compose sprechen mit diesem Socket. Über ihn erteilen sie dem Docker-Daemon Befehle und fragen ab, was auf dem Host los ist. Wenn man den Socket in einen Container übergibt, kann man Docker aus diesem Container heraus steuern. Traefik nutzt das, um mitzubekommen, welche Container gestartet werden und welche Labels sie tragen. Das Volume

```
/var/run/docker.sock:/var/run/docker.sock
```

werden Sie immer dann finden, wenn Sie ein Image nutzen, das irgendwas mit Docker-Containern anstellt. Traefik muss nur lesen, deshalb ist der Zugriff mit `:ro` (read-only) eingeschränkt.

!!! warning "Der Socket ist der Generalschlüssel"
    Wer auf den Docker-Socket schreiben darf, kann beliebige Container starten – auch solche, die das gesamte Dateisystem des Hosts einhängen. Geben Sie den Socket nur an Images weiter, denen Sie vertrauen, und wenn möglich mit `:ro`.

### Starten

Fahren Sie die Zusammenstellung hoch:

```bash
docker compose up -d
```

Traefik steht auf `restart: always`, wird nach einem Neustart also zurückkommen. Bisher passiert aber noch nichts. Wenn Sie eine beliebige Subdomain Ihres Servers im Browser öffnen, sehen Sie `404 page not found`. Es gibt ja noch keinen Dienst, den Traefik veröffentlichen könnte.

## 2. Einen ersten Dienst veröffentlichen

Es ist an der Zeit, einen ersten Dienst zu veröffentlichen (mit TLS und unter einem schönen Hostnamen). Gut zum Testen eignet sich das kleine Image `traefik/whoami`: Es antwortet auf jede Anfrage mit einer Seite, die zeigt, was beim Container angekommen ist. Wechseln Sie dazu das Verzeichnis (Traefik arbeitet einfach still im Hintergrund und braucht unsere Aufmerksamkeit heute nicht mehr) und legen Sie in einem neuen Ordner eine Datei `docker-compose.yml` an. Ersetzen Sie `00` durch Ihre Teilnehmernummer:

```yaml
services:
  whoami:
    image: traefik/whoami:v1.12
    restart: always
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.whoami.rule=Host(`whoami.00.liefer.it`)"
      - "traefik.http.routers.whoami.entrypoints=websecure"
    networks:
      - proxy

networks:
  proxy:
    external: true
```

Diesen Schnipsel können Sie als Referenz für weitere Projekte nutzen. Wichtig ist Folgendes:

- Traefik wird über die Labels konfiguriert. `traefik.enable=true` schaltet den Container für Traefik frei.
- Jeder Container bekommt einen `router`, danach folgt ein Name, der hier `whoami` lautet. Für weitere Container müssen Sie einen anderen Router-Namen vergeben.
- Der Router bekommt eine Regel, nach der Traefik den eingehenden Verkehr filtern soll. Hier ist die Regel auf die Subdomain gesetzt.
- `entrypoints=websecure` veröffentlicht den Dienst per HTTPS. Um das Zertifikat müssen Sie sich nicht kümmern.
- Lauscht ein Container an mehreren oder ungewöhnlichen Ports, sagen Sie Traefik mit einem weiteren Label, wohin es den Verkehr schicken soll, zum Beispiel: `traefik.http.services.whoami.loadbalancer.server.port=3000`
- Andere Filter-Regeln erklärt die (recht gute) [Doku von Traefik](https://doc.traefik.io/traefik/)

Jetzt sollte auch klar werden, warum wir das Kunststück mit dem Netzwerk eingebaut haben. Wenn Sie ein Compose-Projekt mit der gesamten Infrastruktur und Traefik haben, kann das dauerhaft laufen. Davon unabhängig können Sie andere Projekte in eigenen Compose-Files hoch- und runterfahren.

Fahren Sie den Dienst mit `docker compose up -d` hoch und öffnen Sie `https://whoami.00.liefer.it`. Am Anfang wird sich der Browser beklagen – Traefik fängt sofort an, ein Zertifikat passend zur Host-Regel zu bestellen. Das dauert meist nur Sekunden, höchstens wenige Minuten.

## 3. WordPress-Beispiel hinter Traefik veröffentlichen

Jetzt kommt die WordPress-Zusammenstellung aus Lab 3 wieder ins Spiel. Bisher hat sie Port 80 selbst belegt, jetzt soll Traefik den Verkehr übernehmen. Dafür sind drei Änderungen nötig:

- Die Zeilen `ports:` fallen weg. Nur Traefik lauscht an Port 80 und 443.
- Der WordPress-Container kommt zusätzlich ins Netzwerk `proxy` und bekommt Labels.
- Die Datenbank bleibt im internen Netz der Zusammenstellung. Traefik und andere Projekte müssen sie nicht sehen.

```yaml
services:
  db:
    image: mysql:8.4
    volumes:
      - ./data/db/:/var/lib/mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: secret123root
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: 12345wordpress54321
    networks:
      - default

  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    restart: always
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: 12345wordpress54321
    volumes:
      - ./data/wordpress:/var/www/html/wp-content
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.blog.rule=Host(`blog.00.liefer.it`)"
      - "traefik.http.routers.blog.entrypoints=websecure"
    networks:
      - default
      - proxy

networks:
  proxy:
    external: true
```

Der WordPress-Container hängt jetzt in zwei Netzen: im internen Netz `default`, über das er die Datenbank erreicht, und im Netz `proxy`, über das Traefik ihn erreicht. Welches Netz Traefik benutzen soll, haben wir beim Start von Traefik mit `--providers.docker.network=proxy` festgelegt.

Fahren Sie die Zusammenstellung hoch und öffnen Sie `https://blog.00.liefer.it`. WordPress richtet sich jetzt unter dieser Adresse ein.

!!! tip "Mehrere Instanzen nebeneinander"
    Kopieren Sie den Ordner und ändern Sie nur den Router-Namen und die Subdomain (z.B. `blog2`). Schon laufen zwei unabhängige WordPress-Instanzen auf einem Server, beide mit eigenem Zertifikat – und keine muss sich um Port 80 streiten.

## 4. Optional: Das Dashboard von Traefik

Traefik bringt eine Weboberfläche mit, die zeigt, welche Router und Dienste es kennt. Sie ist praktisch, um Fehler zu finden, sollte aber nicht ohne Passwort im Netz stehen. Erzeugen Sie zuerst einen Passwort-Hash (das Werkzeug `htpasswd` steckt im Paket `apache2-utils`):

```bash
htpasswd -nbB admin 'MeinPasswort'
```

Ergänzen Sie im Traefik-Compose-File unter `command` die Zeile `- --api.dashboard=true` und beim Traefik-Container diese Labels. Den Hash fügen Sie hinter `users=` ein und verdoppeln darin jedes `$` zu `$$`:

```yaml
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.dashboard.rule=Host(`traefik.00.liefer.it`)"
      - "traefik.http.routers.dashboard.entrypoints=websecure"
      - "traefik.http.routers.dashboard.service=api@internal"
      - "traefik.http.routers.dashboard.middlewares=dashboard-auth"
      - "traefik.http.middlewares.dashboard-auth.basicauth.users=admin:$$2y$$05$$..."
```

Nach `docker compose up -d` finden Sie das Dashboard unter `https://traefik.00.liefer.it`.
