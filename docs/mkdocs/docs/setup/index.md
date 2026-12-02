# :material-wrench: Docker einrichten

Die Software Docker hat das Unternehmen Docker Inc. ursprünglich in zwei Varianten angeboten: _Docker Enterprise_ und _Docker Community_. Nachdem die Enterprise-Sparte an Mirantis verkauft wurde, sind nur noch die Open-Source-Variante _Docker Community_ und _Docker Desktop_ interessant.

## Für Windows und macOS

Es gibt Docker Desktop mit grafischer Oberfläche für Windows und macOS (und inzwischen auch für Linux):

- [Download bei Docker Inc.](https://www.docker.com/products/docker-desktop)

![ ](macos.png){: style="width:50%"}

!!! note "Bezahlen für Docker Desktop"
    Docker Desktop ist kostenlos für Privatleute, Bildung, nicht kommerzielle Open-Source-Projekte und kleine Unternehmen. Unternehmen mit mehr als 250 Beschäftigten oder mehr als 10 Millionen US-Dollar Jahresumsatz sowie Behörden brauchen für die berufliche Nutzung ein bezahltes Abo (Pro, Team oder Business): [https://www.docker.com/pricing](https://www.docker.com/pricing)

    Die Docker Engine selbst (also alles, was auf dem Linux-Server läuft) ist Open Source und davon nicht betroffen.

## Für Linux und Linux-Server

Linux-Desktop-Nutzer kommen auch gut ohne grafische Oberfläche aus. Auf dem Server gibt es ohnehin keinen Grund für grafische Oberflächen.

Die Paketquellen der gängigen Linux-Distributionen sind keine geeignete Anlaufstelle. Die Container-Welt ist zu schnelllebig.

Es gibt Paketquellen (.deb und .rpm) [direkt von Docker Inc.](https://docs.docker.com/engine/install/). Der schnellste Weg zur Docker-Engine auf dem Server ist das Installations-Skript:

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

Das Skript lädt Docker herunter und installiert es. Anschließend sollten Sie den aktuellen Benutzer zur Gruppe `docker` hinzufügen, damit Sie auch als normaler Benutzer auf den Docker-Daemon und die laufenden Container einwirken können:

```
sudo usermod -aG docker $USER
```

### Docker-Compose

Unter Windows und macOS müssen Sie Docker-Compose nicht separat installieren, es ist Teil der Desktop-Umgebung.

Unter Linux war Docker-Compose früher ein separates Programm, das in Python geschrieben ist.

Heute ist Compose eine Erweiterung der Docker-CLI (Compose V2) und in den Paketquellen von Docker enthalten. Das Installations-Skript richtet das Plugin gleich mit ein. Prüfen können Sie das mit:

```
docker compose version
```

Falls es fehlt, installieren Sie es nach mit:

```
apt install docker-compose-plugin
```

Wenn Sie irgendwo Anleitungen mit `docker-compose` finden, lassen Sie den Bindestrich weg und schreiben: `docker compose`

### Nach der Installation

Wenn Docker und Docker-Compose installiert sind, geht es in [Lab 1](/lab1/) weiter mit den ersten Kommandozeilen-Befehlen.
