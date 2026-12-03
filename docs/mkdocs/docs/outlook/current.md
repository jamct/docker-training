# Aktuelles: Rate-Limiting im Hub

Seit Ende 2020 beschränkt Docker lesende Zugriffe auf den Docker Hub (per API-Rate-Limiting). Aktuell gelten folgende Grenzen:

| Nutzer                                | Pulls pro 6 Stunden                      |
| ------------------------------------- | ---------------------------------------- |
| Nicht angemeldet                      | 100 (pro IPv4-Adresse bzw. IPv6-/64-Netz) |
| Angemeldet, kostenloser Personal-Account | 200                                    |
| Pro, Team, Business                   | unbegrenzt (Fair Use)                    |

Für 2025 hatte Docker deutlich schärfere Limits angekündigt (10 Pulls pro Stunde ohne Anmeldung), diese Pläne aber vorerst wieder zurückgestellt. Prüfen Sie den aktuellen Stand in der [Docker-Dokumentation](https://docs.docker.com/docker-hub/usage/pulls/).

## Rate-Limit und automatische Updates

Das Limit wird zum Problem, wenn ein Werkzeug ständig beim Hub nachfragt, ob es neue Images gibt – etwa ein Update-Tool wie WUD aus [Lab 6](../lab6/index.md). WUD geht damit von Haus aus sparsam um:

- Ohne weitere Einstellung prüft WUD nur einmal pro Stunde (`WUD_WATCHER_LOCAL_CRON`, Standard: `0 * * * *`).
- Bei Images aus dem Docker Hub vergleicht WUD standardmäßig nur Tags, nicht die Prüfsumme (Digest). Erst das Label `wud.watch.digest=true` schaltet das ein.
- Container, die WUD nicht beobachten soll, nehmen Sie mit dem Label `wud.watch=false` heraus. Umgekehrt geht es auch: Mit `WUD_WATCHER_LOCAL_WATCHBYDEFAULT=false` beobachtet WUD nur Container, die das Label `wud.watch=true` tragen.

Wenn Sie viele Container beobachten und kurze Intervalle wollen, ist also etwas Dreisatz nötig: Anzahl beobachteter Hub-Images × Prüfläufe in 6 Stunden sollte deutlich unter dem Limit bleiben.

## Limit erhöhen

Das Limit kann man erhöhen. Dafür reicht schon ein kostenloser Account und ein passendes Token (ein Personal Access Token, angelegt in den Account-Einstellungen im Hub). WUD übergeben Sie die Zugangsdaten so:

```
WUD_REGISTRY_HUB_PUBLIC_LOGIN=<Docker-ID>
WUD_REGISTRY_HUB_PUBLIC_PASSWORD=<Token>
```

Details stehen in der [Doku von WUD](https://getwud.app/docs/configuration/registries/hub/). Als angemeldeter Benutzer liegt das Limit bei 200 Anfragen in 6 Stunden.

Wenn Sie das Limit ganz loswerden wollen, buchen Sie ein bezahltes Abo bei Docker (Pro, Team oder Business). Oder Sie weichen für eigene Images auf eine andere Registry wie ghcr.io aus.
