# :material-flask: Lab 6: Container automatisch aktualisieren

Eine häufige Frage: Wie schaffe ich es, dass meine Images immer aktuell sind? Wie reagiere ich automatisch auf Updates durch die Maintainer? Ich will mich ja nicht aktiv mit meinen Containern beschäftigen!

Für diesen Zweck gibt es _What's up Docker?_ (kurz: WUD). WUD prüft regelmäßig in den Registries, ob es für die Images der laufenden Container neuere Versionen gibt. Das Ergebnis zeigt es in einer Weboberfläche an, auf Wunsch auch als Benachrichtigung. Und wenn Sie wollen, spielt WUD die Updates gleich selbst ein.

!!! note "Und Watchtower?"
    Viele ältere Anleitungen empfehlen dafür _Watchtower_ (`containrrr/watchtower`). Das Projekt wurde im Dezember 2025 archiviert und wird nicht mehr gepflegt; mit aktuellen Docker-Versionen funktioniert es nicht mehr zuverlässig. Wenn Sie Watchtower noch im Einsatz haben, sollten Sie umsteigen.

## 1. WUD einrichten

Legen Sie einen neuen Ordner `wud` an und darin eine `docker-compose.yml`. Ersetzen Sie wie in Lab 5 die `00` durch Ihre Teilnehmernummer und vergeben Sie ein eigenes Passwort:

```yaml
services:
  wud:
    image: getwud/wud:9
    restart: always
    environment:
      - TZ=Europe/Berlin
      - WUD_AUTH_ADMIN_USER=admin
      - WUD_AUTH_ADMIN_PASSWORD=bitte-aendern
      - WUD_WATCHER_LOCAL_CRON=*/15 * * * *

      # Trigger "auto": spielt Updates ohne Nachfrage ein
      - WUD_TRIGGER_DOCKERCOMPOSE_AUTO_FILE=/wud/stack/docker-compose.yml
      - WUD_TRIGGER_DOCKERCOMPOSE_AUTO_INCLUDEBYDEFAULT=false
      - WUD_TRIGGER_DOCKERCOMPOSE_AUTO_BACKUP=true
      - WUD_TRIGGER_DOCKERCOMPOSE_AUTO_PRUNE=true

      # Trigger "manual": Updates nur per Klick in der Oberfläche
      - WUD_TRIGGER_DOCKERCOMPOSE_MANUAL_FILE=/wud/stack/docker-compose.yml
      - WUD_TRIGGER_DOCKERCOMPOSE_MANUAL_AUTO=false
      - WUD_TRIGGER_DOCKERCOMPOSE_MANUAL_INCLUDEBYDEFAULT=false
      - WUD_TRIGGER_DOCKERCOMPOSE_MANUAL_BACKUP=true
      - WUD_TRIGGER_DOCKERCOMPOSE_MANUAL_PRUNE=true
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./:/wud/stack
      - wud-store:/store
    networks:
      - proxy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.wud.rule=Host(`wud.00.liefer.it`)"
      - "traefik.http.routers.wud.entrypoints=websecure"
      - "traefik.http.services.wud.loadbalancer.server.port=3000"
      - 'wud.tag.include=^\d+\.\d+\.\d+$$'

volumes:
  wud-store:

networks:
  proxy:
    external: true
```

Was die Zeilen bedeuten:

- `WUD_AUTH_ADMIN_USER` und `WUD_AUTH_ADMIN_PASSWORD` legen den Administrator für die Weboberfläche an. Ohne Administrator startet WUD gar nicht. Das Passwort darf keinen Doppelpunkt enthalten, und ein `$` müssen Sie in Compose-Dateien als `$$` schreiben.
- `WUD_WATCHER_LOCAL_CRON` legt fest, wie oft WUD nachschaut – hier alle 15 Minuten. Ohne diese Angabe prüft WUD stündlich.
- Die Zeilen mit `TRIGGER` richten zwei sogenannte Trigger ein. Ein Trigger ist eine Aktion, die WUD bei einem Update ausführt. Beide sind vom Typ `dockercompose`: Sie tragen die neue Version in die Compose-Datei ein (und legen vorher eine Sicherung `docker-compose.yml.back` an), laden das neue Image, erzeugen den Container neu und räumen das alte Image weg. Der Trigger `auto` macht das von selbst, der Trigger `manual` nur auf Knopfdruck. `INCLUDEBYDEFAULT=false` bedeutet: Kein Container wird automatisch aktualisiert, solange er sich nicht per Label dafür anmeldet.
- Damit WUD die Compose-Datei bearbeiten kann, hängt der Ordner unter `/wud/stack` im Container.
- WUD bekommt den Docker-Socket aus Lab 5 – diesmal ohne `:ro`, denn WUD soll Container nicht nur sehen, sondern auch ersetzen. Mit `:ro` könnte WUD Updates nur anzeigen.
- Mit den Traefik-Labels ist die Oberfläche unter `https://wud.00.liefer.it` erreichbar.
- Das Label `wud.tag.include` gilt für WUD selbst. Dazu gleich mehr.

Starten Sie WUD mit `docker compose up -d` und melden Sie sich an. Beim ersten Start sucht WUD sofort nach Updates. Sie sehen jetzt alle Container auf Ihrem Server, also auch Traefik, whoami und WordPress aus Lab 5.

## 2. Was zählt als Update? Labels an den Containern

Standardmäßig überwacht WUD alle laufenden Container. Damit WUD sinnvolle Ergebnisse liefert, braucht es bei vielen Images einen Hinweis, welche Tags überhaupt in Frage kommen. Denn im Docker-Hub liegen neben `1.28.3` auch Tags wie `1.29.0-alpine-perl` oder `mainline`. Mit dem Label `wud.tag.include` und einem regulären Ausdruck beschränken Sie die Suche, zum Beispiel bei Traefik aus Lab 5:

```yaml
  traefik:
    image: traefik:v3.7
    labels:
      # Nur Versionen wie v3.7.18 als Update werten (keine Betas o. Ä.)
      - 'wud.tag.include=^v\d+\.\d+\.\d+$$'
```

Dollarzeichen müssen Sie in Compose-Dateien verdoppeln, daher das `$$` am Ende. Nach dem Ändern der Labels den Container neu starten: `docker compose up -d`.

Container mit dem Tag `latest` (bei uns `wordpress:latest`) sind ein Sonderfall. Da gibt es keine Versionsnummer zum Vergleichen. Ändert sich das Image, bleibt der Tag gleich, nur die Prüfsumme (der Digest) ändert sich. Sie haben zwei Möglichkeiten:

- Mit `wud.watch.digest=true` vergleicht WUD die Prüfsumme. Bei Images aus dem Docker-Hub ist das standardmäßig ausgeschaltet, um das Rate-Limit zu schonen (mehr dazu im [Ausblick](../outlook/current.md)).
- Mit `wud.watch=false` schließen Sie den Container von der Überwachung aus.

Besser ist es, auf `latest` zu verzichten und feste Versionen einzutragen (z.B. `wordpress:6.9.0`). Dann weiß WUD, wo Sie stehen, und Sie wissen es auch.

## 3. Updates automatisch einspielen

Bisher meldet WUD nur. Um das automatische Aktualisieren auszuprobieren, ergänzen Sie in der Compose-Datei von WUD einen Container, der bewusst mit einer alten Nginx-Version startet:

```yaml
  nginx-patch:
    image: nginx:1.28.0
    restart: always
    networks:
      - proxy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.nginx-patch.rule=Host(`nginx-patch.00.liefer.it`)"
      - "traefik.http.routers.nginx-patch.entrypoints=websecure"
      - 'wud.tag.include=^1\.28\.\d+$$'
      - "wud.trigger.include=dockercompose.auto:patch"
```

Die beiden WUD-Labels bedeuten: Nur Versionen aus der Reihe 1.28 kommen in Frage, und der Trigger `auto` darf Patch-Updates (also 1.28.0 auf 1.28.3, aber nicht auf 1.29) selbst einspielen. Fahren Sie die Zusammenstellung mit `docker compose up -d` hoch und klicken Sie in der Oberfläche auf **Watch now** (oder warten Sie auf den nächsten Suchlauf). Dann passiert Folgendes:

1. WUD findet die neueste passende Version, z.B. `1.28.3`.
2. Der Trigger legt eine Sicherung `docker-compose.yml.back` an und ändert in der `docker-compose.yml` die Zeile `image: nginx:1.28.0`.
3. WUD lädt das neue Image, erstellt den Container neu und löscht das alte Image.

Schauen Sie danach in die Compose-Datei: Dort steht jetzt die neue Version. Die Datei bleibt also die Wahrheit darüber, was auf dem Server läuft.

Statt `:patch` können Sie auch `:minor` angeben. Dann spielt WUD alles innerhalb von 1.x automatisch ein (passend dazu `wud.tag.include=^1\.\d+\.\d+$$`), nur 2.0 bleibt Handarbeit.

## 4. Updates per Klick

Bei Datenbanken und anderen kritischen Diensten will man Updates nicht blind einspielen. Dafür gibt es den Trigger `manual`. Er läuft nie von selbst, sorgt aber dafür, dass WUD bei dem Container einen Knopf **Update** anzeigt:

```yaml
  nginx-manual:
    image: nginx:1.26.0
    restart: always
    networks:
      - proxy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.nginx-manual.rule=Host(`nginx-manual.00.liefer.it`)"
      - "traefik.http.routers.nginx-manual.entrypoints=websecure"
      - 'wud.tag.include=^\d+\.\d+\.\d+$$'
      - "wud.trigger.include=dockercompose.manual"
```

Nach `docker compose up -d` öffnen Sie in WUD den Container und klicken auf **Update**. WUD passt wie beim automatischen Update die Version in der Compose-Datei an (mit Sicherung) und erstellt den Container neu.

!!! tip "Empfehlung für die Praxis"
    Ganz ohne Risiko sind automatische Updates nicht. Ein guter Kompromiss: Automatische Updates im Testsystem, Benachrichtigungen einschalten und in Produktion per Hand aktualisieren.

## 5. Benachrichtigungen

Damit Sie nicht ständig in die Oberfläche schauen müssen, kann WUD Bescheid geben. Am einfachsten geht das mit der App [ntfy](https://ntfy.sh) auf dem Handy. Denken Sie sich ein schwer erratbares Topic aus, abonnieren Sie es in der App und ergänzen Sie bei WUD:

```yaml
      - WUD_TRIGGER_NTFY_HANDY_URL=https://ntfy.sh
      - WUD_TRIGGER_NTFY_HANDY_TOPIC=mein-geheimes-topic-12345
```

WUD kennt viele weitere Wege (E-Mail, MQTT, Gotify, Webhooks, …). Die [Doku von WUD](https://getwud.app/docs/configuration/triggers/) listet alle auf.

## 6. Private Registries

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

Wie Sie eigene Images automatisch bauen und dann mit WUD ausrollen, zeigt [Lab 8](../lab8/index.md).
