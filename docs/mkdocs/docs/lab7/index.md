# :material-flask: Lab 7: Nützliche Helfer

Container lösen alte Probleme und schaffen einige neue. Gegen diese gibt es ein paar nützliche Helfer.

## 1. Eine grafische Oberfläche: Arcane

Docker bedient man meist auf der Kommandozeile, oder – noch besser – gar nicht (weil Automationen den Job erledigen). Gerade auf Servern, die von vielen Nutzern zum Dockern benutzt werden, will man vielleicht aber mal überprüfen, was auf dem Host passiert und das ggf. auch Nicht-Entwicklern zeigen. Eine Kommandozeile ist da nicht der richtige Weg. Für diese Zielgruppe gibt es grafische Oberflächen.

Eine gute Wahl ist die Open-Source-Oberfläche [Arcane](https://getarcane.app) (BSD-Lizenz). Sie zeigt Container, Images, Netzwerke und Volumes, liefert Logs und Auslastung live und verwaltet Compose-Projekte. Die Compose-Dateien bleiben dabei ganz normale Dateien in einem Ordner auf dem Server. Man kann sie in der Oberfläche oder auf der Kommandozeile bearbeiten – beide Seiten sehen dasselbe.

### Arcane einrichten

Arcane braucht einen Schlüssel, mit dem es gespeicherte Geheimnisse verschlüsselt. Erzeugen Sie ihn auf dem Server:

```bash
openssl rand -hex 32
```

Legen Sie dann einen Ordner `arcane` an und darin eine `docker-compose.yml`. Tragen Sie den Schlüssel ein und ersetzen Sie wie gewohnt die `00` durch Ihre Teilnehmernummer:

```yaml
services:
  arcane:
    image: ghcr.io/getarcaneapp/manager:latest
    restart: always
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - arcane-data:/app/data
      - /opt/docker:/opt/docker
    environment:
      - ARCANE_APP_URL=https://arcane.00.liefer.it
      - ARCANE_ENCRYPTION_KEY=<Ausgabe von openssl rand -hex 32>
      - ARCANE_PROJECTS_DIRECTORY=/opt/docker
    cgroup: host
    networks:
      - proxy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.arcane.rule=Host(`arcane.00.liefer.it`)"
      - "traefik.http.routers.arcane.entrypoints=websecure"
      - "traefik.http.services.arcane.loadbalancer.server.port=3552"

volumes:
  arcane-data:

networks:
  proxy:
    external: true
```

Was die Zeilen bedeuten:

- Den Docker-Socket kennen Sie aus Lab 5. Arcane soll Container nicht nur anzeigen, sondern auch starten, stoppen und löschen. Deshalb gibt es hier kein `:ro`.
- Im Volume `arcane-data` speichert Arcane seine Datenbank mit Benutzern und Einstellungen.
- `/opt/docker` ist der Ordner für Compose-Projekte. Der Pfad ist innen und außen gleich. So zeigen relative Angaben wie `./data` in einer Compose-Datei für Arcane und für Docker auf denselben Ordner.
- `ARCANE_APP_URL` muss zu der Adresse passen, unter der Sie Arcane aufrufen.
- Traefik veröffentlicht die Oberfläche wie gewohnt über Labels. Arcane lauscht an Port 3552, deshalb das Label mit dem Port. Die Live-Ansichten nutzen Websockets, die Traefik ohne weitere Einstellung durchreicht.

Starten Sie Arcane mit `docker compose up -d`. Beim ersten Start erzeugt Arcane ein Passwort für den Benutzer `arcane`. So holen Sie es aus dem Container:

```bash
docker compose cp arcane:/app/data/initial-admin-password .
cat initial-admin-password
```

Melden Sie sich unter `https://arcane.00.liefer.it` an:

- Benutzername: `arcane`
- Passwort: der Inhalt der Datei `initial-admin-password`

Arcane fordert Sie dann auf, ein neues Passwort zu vergeben. Löschen Sie anschließend die Datei `initial-admin-password` vom Server.

### Ausprobieren

Schauen Sie sich in der Oberfläche um:

- Unter den Containern finden Sie alles wieder, was Sie heute gestartet haben: Traefik, whoami, WordPress, WUD. Öffnen Sie einen Container und schauen Sie in die Logs und die Auslastung.
- Legen Sie in Arcane ein neues Projekt an, zum Beispiel einen zweiten whoami-Container unter `whoami2.00.liefer.it` (die Compose-Datei aus Lab 5 können Sie einfügen und anpassen). Schauen Sie danach auf der Kommandozeile in `/opt/docker`: Dort liegt jetzt ein Ordner mit einer ganz normalen `docker-compose.yml`.
- Werfen Sie einen Blick in die Images. Welche davon werden gar nicht mehr benutzt?

!!! tip "Projekte von Anfang an in einen Ordner legen"
    Wer seine Compose-Projekte gleich unter `/opt/docker` anlegt (also etwa `/opt/docker/traefik`, `/opt/docker/wud`), hat alles an einer Stelle: für Backups, für ein Git-Repo und für die Oberfläche.

!!! warning "Eine Oberfläche mit Generalschlüssel"
    Wer sich bei Arcane anmelden kann, hat über den Docker-Socket die volle Kontrolle über den Server. Vergeben Sie ein starkes Passwort. In Unternehmen sollte so eine Oberfläche nicht offen im Internet stehen, sondern nur im internen Netz oder per VPN erreichbar sein. Arcane kann außerdem Single Sign-on per OIDC.
