# :material-flask: Lab 4: Netzwerke in Docker

Bisher haben wir Netzwerke einfach benutzt: Container waren über `-p` erreichbar, und in Lab 3 hat WordPress die Datenbank unter dem Namen `db` gefunden. In diesem Lab schauen wir genauer hin. Jeder Container bekommt von Docker einen eigenen Netzwerk-Stack (einen _Network Namespace_) mit eigenen Schnittstellen, IP-Adressen und Routen. Wie dieser Stack mit dem Rest der Welt verbunden ist, bestimmt der Netzwerk-Treiber:

| Treiber | Was passiert | Typischer Einsatz |
|---|---|---|
| `bridge` (Standard) | Container hängen an einer virtuellen Bridge auf dem Host, nach außen per NAT | fast alles |
| eigenes `bridge`-Netz | wie oben, aber Container finden sich per Name | Compose-Projekte, Traefik |
| `host` | Container benutzt direkt den Netzwerk-Stack des Hosts | viele Ports, Performance, Discovery |
| `none` | nur Loopback, kein Netz | Batch-Jobs, die nichts senden dürfen |
| `macvlan` / `ipvlan` | Container bekommt eine eigene Adresse im lokalen Netz | Container „wie ein eigenes Gerät“ im LAN |
| `overlay` | Netz über mehrere Docker-Hosts hinweg | Docker Swarm |

Für die Experimente reicht das kleine Image `alpine`. Es bringt `ping`, `wget`, `nslookup` und `ip` mit.

## 1. Das Standard-Netz `bridge`

Schauen Sie zuerst, welche Netze es auf Ihrem Server gibt:

```bash
docker network ls
```

Drei Netze sind immer da: `bridge`, `host` und `none`. Auf dem Host selbst finden Sie die Bridge als Netzwerkschnittstelle `docker0`:

```bash
ip addr show docker0
```

Starten Sie zwei Container ohne weitere Angaben. Sie landen automatisch im Netz `bridge`:

```bash
docker run -d --name eins alpine sleep 1d
docker run -d --name zwei alpine sleep 1d
docker network inspect bridge
```

Unter `Containers` sehen Sie beide mit ihren IP-Adressen (meist aus `172.17.0.0/16`). Versuchen Sie, von `eins` aus `zwei` zu erreichen – einmal per IP-Adresse (nehmen Sie die Adresse von `zwei` aus der Ausgabe), einmal per Name:

```bash
docker exec eins ping -c 2 172.17.0.3
docker exec eins ping -c 2 zwei
```

Per IP klappt es, per Name nicht. Im Standard-Netz gibt es keine Namensauflösung zwischen Containern. Und IP-Adressen von Containern ändern sich bei jedem Neustart. Das Standard-Netz ist deshalb nur für einzelne Container gedacht.

## 2. Eigene Bridge-Netze

Legen Sie ein eigenes Netz an und hängen Sie die beiden Container zusätzlich hinein:

```bash
docker network create testnetz
docker network connect testnetz eins
docker network connect testnetz zwei
docker exec eins ping -c 2 zwei
```

Jetzt klappt es auch per Name. In eigenen Netzen betreibt Docker einen kleinen DNS-Server (unter der Adresse `127.0.0.11` in jedem Container), der die Namen der Container auflöst:

```bash
docker exec eins cat /etc/resolv.conf
docker exec eins nslookup zwei
```

Genau das macht Docker-Compose automatisch: Für jedes Projekt legt es ein Netz namens `<projekt>_default` an, und jeder Dienst ist unter seinem Namen erreichbar. Deshalb konnte WordPress in Lab 3 die Datenbank unter `db` finden.

Ein Container kann in mehreren Netzen hängen. Das ist das Werkzeug, um Dinge zu trennen: Eine Datenbank hängt nur im Netz ihres Projekts, der Webserver zusätzlich in einem Netz, das ein Reverse-Proxy erreicht. Das nutzen wir in Lab 5 mit Traefik.

Räumen Sie auf:

```bash
docker rm -f eins zwei
docker network rm testnetz
```

## 3. Ports veröffentlichen

Container in einem Bridge-Netz sind von außen nicht erreichbar. Erst `-p` öffnet einen Port:

```bash
docker run -d --name web -p 8080:80 nginx:alpine
```

Docker richtet dafür eine NAT-Regel ein: Was an Port 8080 des Hosts ankommt, landet an Port 80 im Container. Soll ein Dienst nur auf dem Server selbst erreichbar sein (etwa eine Datenbank, auf die nur ein lokaler Prozess zugreift), binden Sie den Port an die Loopback-Adresse:

```bash
docker run -d --name web-lokal -p 127.0.0.1:8081:80 nginx:alpine
curl -s localhost:8081 | head -4
```

Von außen ist Port 8081 jetzt nicht erreichbar, auf dem Server selbst schon.

!!! warning "Veröffentlichte Ports und die Firewall"
    Docker trägt seine Regeln direkt in die Paketfilter-Tabellen des Kernels ein. Eine Firewall wie `ufw` bekommt davon nichts mit: Ein Port, der mit `-p 5432:5432` veröffentlicht ist, steht im Internet, auch wenn `ufw` ihn angeblich blockiert. Veröffentlichen Sie deshalb nur, was wirklich nach außen soll, und nutzen Sie `127.0.0.1:` für alles andere.

```bash
docker rm -f web web-lokal
```

## 4. Interne Netze ohne Internet

Manche Container sollen gar nicht nach draußen telefonieren dürfen. Dafür gibt es interne Netze:

```bash
docker network create --internal abgeschottet
docker run --rm --network abgeschottet alpine wget -T 5 -q -O- https://example.org
```

Der Abruf scheitert. Container im selben internen Netz können sich aber weiterhin untereinander erreichen. In Compose sieht das so aus:

```yaml
networks:
  backend:
    internal: true
```

```bash
docker network rm abgeschottet
```

## 5. Kein Netz: `none`

Mit `--network none` bekommt ein Container nur die Loopback-Schnittstelle:

```bash
docker run --rm --network none alpine ip addr
```

Sie sehen nur `lo`. Das ist nützlich für Jobs, die Daten aus einem Volume verarbeiten und dabei garantiert nichts nach außen senden sollen.

## 6. Das Host-Netz

Mit `--network host` verzichtet Docker auf die Trennung. Der Container benutzt direkt den Netzwerk-Stack des Servers:

```bash
docker run --rm --network host alpine ip addr
```

Jetzt sehen Sie alle Schnittstellen des Servers, inklusive der öffentlichen IP-Adresse. Ein Webserver in diesem Modus lauscht direkt an Port 80 des Hosts, `-p` ist überflüssig und wird ignoriert. (Achtung: Läuft noch etwas an Port 80, etwa WordPress aus Lab 3, gibt es einen Konflikt.)

```bash
docker run -d --name web-host --network host nginx:alpine
curl -s localhost | head -4
docker rm -f web-host
```

Wofür man das braucht:

- **Performance:** Es gibt kein NAT dazwischen.
- **Viele Ports:** Manche Anwendungen brauchen Hunderte Ports (etwa VoIP-Server für RTP).
- **Broadcast und Multicast:** Programme, die Geräte im Netz per Broadcast, mDNS oder SSDP suchen (Smart-Home-Zentralen, Medienserver, DHCP-Server), sehen im Host-Modus dieselben Pakete wie der Server selbst.

Der Preis: Der Container ist nicht mehr vom Netz des Hosts getrennt, und zwei Container können nicht denselben Port benutzen.

## 7. Ein Container als eigenes Gerät im lokalen Netz: `macvlan`

Manchmal soll ein Container im lokalen Netz auftauchen wie ein eigenes Gerät: mit eigener IP-Adresse aus dem LAN, eigener MAC-Adresse, erreichbar für alle anderen Geräte – und er soll auch Broadcast- und Multicast-Pakete empfangen. Der Host-Modus erfüllt das nur halb, denn der Container teilt sich Adresse und Ports mit dem Server. Die Lösung ist der Treiber `macvlan`: Docker hängt den Container mit einer eigenen MAC-Adresse direkt an die Netzwerkkarte des Hosts. Für den Switch und den Router sieht das aus wie ein weiteres Gerät am Kabel. Weil der Container im selben Layer-2-Segment hängt, kommen bei ihm auch alle Broadcasts an.

!!! note "Nicht auf dem Workshop-Server"
    Cloud-Anbieter lassen nur die MAC-Adressen durch, die sie selbst vergeben haben. Auf Ihrem Workshop-Server bei Hetzner funktioniert `macvlan` deshalb nicht. Das Beispiel ist für Server im eigenen Netz gedacht, etwa im Büro oder zu Hause.

Ein Beispiel für ein typisches Heimnetz mit Fritzbox (`192.168.178.0/24`, Router auf `.1`). Die Fritzbox verteilt per DHCP normalerweise Adressen von `.20` bis `.200`. Docker darf diese Adressen nicht benutzen, denn Docker fragt keinen DHCP-Server, sondern vergibt Adressen selbst. Deshalb bekommt Docker mit `--ip-range` einen eigenen Bereich außerhalb des DHCP-Pools, hier `.224` bis `.239`:

```bash
docker network create -d macvlan \
  --subnet=192.168.178.0/24 \
  --gateway=192.168.178.1 \
  --ip-range=192.168.178.224/28 \
  -o parent=eth0 \
  lan
```

`parent` ist die Netzwerkkarte des Hosts, über die das LAN erreichbar ist (`ip addr` verrät den Namen, oft `eth0`, `eno1` oder `enp3s0`). In Compose bekommt ein Container dann eine feste Adresse:

```yaml
services:
  web:
    image: nginx:alpine
    restart: always
    networks:
      lan:
        ipv4_address: 192.168.178.230

networks:
  lan:
    external: true
```

Jetzt ist `http://192.168.178.230` von jedem Gerät im Heimnetz erreichbar. Was Sie wissen müssen:

- **Der Host selbst erreicht den Container nicht.** Das ist eine Einschränkung im Linux-Kernel: Pakete zwischen der Netzwerkkarte und ihren macvlan-Ablegern werden nicht durchgereicht. Abhilfe: Hängen Sie den Container zusätzlich in ein Bridge-Netz, oder legen Sie auf dem Host eine eigene macvlan-Schnittstelle an, über die er die Container erreicht:

    ```bash
    ip link add lan-shim link eth0 type macvlan mode bridge
    ip addr add 192.168.178.223/32 dev lan-shim
    ip link set lan-shim up
    ip route add 192.168.178.224/28 dev lan-shim
    ```

    Diese Einstellungen überleben keinen Neustart. Auf Dauer gehören sie in die Netzwerkkonfiguration des Servers (z.B. Netplan oder systemd-networkd).

- **Die Netzwerk-Hardware muss mitspielen.** Eine Netzwerkkarte mit vielen MAC-Adressen braucht den sogenannten Promiscuous-Modus. Läuft Docker in einer VM, muss das der Hypervisor erlauben (bei VMware etwa „Promiscuous Mode“ und „Forged Transmits“ am vSwitch).
- **WLAN funktioniert meist nicht.** Access-Points akzeptieren in der Regel nur eine MAC-Adresse pro verbundenem Gerät.
- **Nur unter Linux.** Docker Desktop unter Windows und macOS kann kein macvlan.
- **VLANs:** Heißt der `parent` zum Beispiel `eth0.50`, legt Docker die VLAN-Schnittstelle für VLAN 50 selbst an. So lassen sich Container gezielt in ein bestimmtes VLAN setzen.

### Die Alternative: `ipvlan`

Der Treiber `ipvlan` im Modus `l2` funktioniert ähnlich, aber alle Container teilen sich die MAC-Adresse der Netzwerkkarte des Hosts. Das hilft, wenn der Switch oder der Hypervisor nicht viele MAC-Adressen pro Port verträgt:

```bash
docker network create -d ipvlan \
  --subnet=192.168.178.0/24 \
  --gateway=192.168.178.1 \
  --ip-range=192.168.178.224/28 \
  -o ipvlan_mode=l2 -o parent=eth0 \
  lan-ipvlan
```

Der Nachteil: Geräte, die sich an der MAC-Adresse orientieren (etwa ein DHCP-Server, der feste Adressen vergibt, oder die Geräteliste der Fritzbox), können die Container nicht auseinanderhalten.

### Welcher Weg für Broadcasts?

| | Host-Netz | macvlan | ipvlan (l2) |
|---|---|---|---|
| Eigene IP-Adresse im LAN | nein | ja | ja |
| Eigene MAC-Adresse | nein | ja | nein |
| Empfängt Broadcast/Multicast | ja | ja | ja |
| Host erreicht Container direkt | ja | nein (nur mit Hilfs-Schnittstelle) | nein (nur mit Hilfs-Schnittstelle) |
| Einrichtung | eine Zeile | Netz anlegen, Adressbereich planen | Netz anlegen, Adressbereich planen |

Faustregel: Für einen einzelnen Dienst, der Broadcasts empfangen muss, reicht oft das Host-Netz. Sollen mehrere solche Dienste nebeneinander laufen oder unter eigener Adresse erreichbar sein, ist `macvlan` der richtige Weg.

## 8. Über mehrere Server: `overlay`

Der Vollständigkeit halber: Mit Docker Swarm lassen sich mehrere Docker-Hosts zu einem Cluster verbinden. Der Treiber `overlay` spannt dann ein virtuelles Netz über alle Hosts, sodass sich Container auf verschiedenen Servern per Name erreichen. Ohne Swarm spielt dieser Treiber keine Rolle.
