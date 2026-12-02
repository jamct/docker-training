# :material-flask: Lab 5: Nützliche Helfer

Container lösen alte Problem und schaffen einige neue. Gegen diese gibt es ein paar nützliche Helfer.

## 1. Container updaten

Eine häufige Frage: Wie schaffe ich es, dass meine Images immer aktuell sind? Wie reagiere ich automatisch auf Updates durch die Maintainer? Ich will mich ja nicht aktiv mit meinen Containern beschäftigen!

Für diesen Zweck gibt es _What's up Docker?_ (kurz: WUD). WUD beobachtet Ihre Container, vergleicht deren Images mit der Registry, zeigt verfügbare Updates in einer Weboberfläche an und kann Container auf Wunsch auch automatisch aktualisieren.

!!! note "Und Watchtower?"
    Viele ältere Anleitungen empfehlen dafür _Watchtower_ (`containrrr/watchtower`). Das Projekt wurde im Dezember 2025 archiviert und wird nicht mehr gepflegt; mit aktuellen Docker-Versionen funktioniert es nicht mehr zuverlässig. Wenn Sie Watchtower noch im Einsatz haben, sollten Sie umsteigen.

Diesen Compose-Schnipsel kann man auf einer Docker-Maschine einbauen:

```yaml
  wud:
    image: getwud/wud:9
    restart: always
    ports:
      - 3000:3000
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - WUD_AUTH_ADMIN_USER=admin
      - WUD_AUTH_ADMIN_PASSWORD=bitte-aendern
      - WUD_WATCHER_LOCAL_WATCHBYDEFAULT=false
      - WUD_WATCHER_LOCAL_CRON=*/5 * * * *
      - WUD_TRIGGER_DOCKER_LOCAL_PRUNE=true
```

Was die Zeilen bedeuten:

- `WUD_AUTH_ADMIN_USER` und `WUD_AUTH_ADMIN_PASSWORD` legen den Administrator für die Weboberfläche an. Ohne Administrator startet WUD gar nicht. Achtung: Ein `$` im Passwort müssen Sie in Compose-Dateien als `$$` schreiben.
- `WUD_WATCHER_LOCAL_WATCHBYDEFAULT=false` sorgt dafür, dass WUD nur Container beobachtet, die das ausdrücklich per Label erlauben (dazu gleich mehr).
- `WUD_WATCHER_LOCAL_CRON` legt fest, wie oft WUD nachschaut – hier alle fünf Minuten. Ohne diese Angabe prüft WUD stündlich.
- `WUD_TRIGGER_DOCKER_LOCAL_PRUNE=true` aktiviert einen sogenannten Trigger vom Typ `docker` mit dem selbst gewählten Namen `local`. Dieser Trigger zieht neue Images und erzeugt die Container damit neu. `PRUNE` räumt anschließend das alte Image weg.

Die Weboberfläche erreichen Sie anschließend an Port 3000.

### Der Docker-Socket

`/var/run/docker.sock` ist ein Unix-Socket und kann als Volume in den Container übergeben werden. Um diesen Socket zu verstehen, ist ein kleiner Exkurs nötig:

![ ](https://www.heise.de/select/ct/2019/6/1552302827309625/contentimages/jam.Docker.mbr_IG.jpg)

Die Docker-CLI und auch Docker-Compose sprechen mit diesem Socket. Wenn man den Socket in den Container übergibt, kann man Docker aus einem Container steuern (in diesem Fall: Images pullen und Container ersetzen). Das Volume

```
/var/run/docker.sock:/var/run/docker.sock
```

werden Sie immer dann finden, wenn Sie ein Image nutzen, das irgendwas mit Docker-Containern anstellt. Soll der Container nur auf dem Socket lesen, können Sie das einschränken:

```
/var/run/docker.sock:/var/run/docker.sock:ro
```

Für WUD bedeutet das: Mit `:ro` kann es Updates nur anzeigen, aber nicht selbst einspielen. Wer Updates lieber selbst einspielt, kann das bewusst so wählen.

### Private Registries

Öffentliche Images bei Docker Hub und in der GitHub-Registry (ghcr.io) kann WUD ohne weitere Konfiguration prüfen. Für private Images braucht es Zugangsdaten, die Sie per Umgebungsvariable übergeben, zum Beispiel für die GitHub-Registry:

```yaml
      - WUD_REGISTRY_GHCR_PRIVATE_USERNAME=<GitHub-Benutzername>
      - WUD_REGISTRY_GHCR_PRIVATE_TOKEN=<Token mit read:packages>
```

Und für den Docker Hub (am besten mit einem Personal Access Token statt Kennwort):

```yaml
      - WUD_REGISTRY_HUB_PUBLIC_LOGIN=<Docker-ID>
      - WUD_REGISTRY_HUB_PUBLIC_PASSWORD=<Token>
```

Alternativ akzeptiert WUD in `WUD_REGISTRY_HUB_PUBLIC_AUTH` auch den Base64-kodierten String aus der Datei `~/.docker/config.json`. Die legt Docker an, wenn man sich mit `docker login` an einer Registry anmeldet.

## 1.2. Container updaten lassen

In der Einstellung oben (`WATCHBYDEFAULT=false`) schaut WUD nur auf Container mit einem speziellen Label:

```yaml
  docs:
    image: nginx:alpine
    restart: always
    labels:
      - "wud.watch=true"
      - "wud.watch.digest=true"
```

Das zweite Label braucht eine Erklärung: Tags wie `latest` oder `alpine` sind keine Versionsnummern. Ändert sich das Image, bleibt der Tag gleich, nur die Prüfsumme (der Digest) ändert sich. Mit `wud.watch.digest=true` vergleicht WUD genau diese Prüfsumme. Bei Images aus dem Docker Hub ist das standardmäßig ausgeschaltet (um das Rate-Limit zu schonen), bei anderen Registries wie ghcr.io eingeschaltet.

Aktualisieren die Nginx-Macher ihr Image, haben Sie es spätestens beim nächsten Prüflauf (hier: nach maximal fünf Minuten) im Produktivsystem. Gleiches gilt für eigene Container – vom Push bis zum Produktivsystem können weniger als 10 Minuten vergehen. So langsam fügen sich die Teile zusammen...

### 1.3 Nur melden, nicht aktualisieren

Bei Datenbanken und anderen kritischen Diensten will man Updates nicht blind einspielen. WUD kann auch nur melden. Der Auto-Update-Trigger lässt sich pro Container abschalten:

```yaml
  db:
    image: mariadb:11.4.4
    labels:
      - "wud.watch=true"
      - "wud.trigger.docker.local.enabled=false"
      - 'wud.tag.include=^\d+\.\d+\.\d+$$'
```

Mit `wud.tag.include` und einem regulären Ausdruck beschränken Sie, welche Tags WUD als neue Version in Betracht zieht – hier nur Versionsnummern nach dem Muster `11.4.5`. (Auch hier gilt: Dollarzeichen in Compose-Dateien verdoppeln.) WUD zeigt das Update dann in der Weboberfläche an. Benachrichtigungen per Mail, MQTT, Ntfy, Gotify, Webhook & Co. richten Sie über weitere Trigger ein, die [Doku von WUD](https://getwud.app/docs/configuration/triggers/) listet alle auf.

## 2. Grafische Oberflächen

Docker bedient man meist auf der Kommandozeile, oder – noch besser – gar nicht (weil Automationen den Job erledigen). Gerade auf Servern, die von vielen Nutzern zum Dockern benutzt werden, will man vielleicht aber mal überprüfen, was auf dem Host passiert und das ggf. auch Nicht-Entwicklern zeigen. Eine Kommandozeile ist da nicht der richtige Weg. Für diese Zielgruppe gibt es grafische Oberflächen. Eine gute Wahl ist die Open-Source-Oberfläche _Portainer_.

Zum Betrieb reicht der Compose-Schnipsel:

```
  portainer:
    image: portainer/portainer-ce
    ports:
     - 9443:9443
    restart: always
    volumes:
     - /var/run/docker.sock:/var/run/docker.sock
     - ./portainer:/data
```

Portainer erreichen Sie dann unter `https://<Ihr Server>:9443`. Beim ersten Aufruf warnt der Browser vor dem selbst signierten Zertifikat, danach legen Sie einen Admin-Benutzer an.

![Portainer zeigt in einer Weboberfläche, wie es auf dem Docker-Host aussieht.](portainer.png)
