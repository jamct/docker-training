# Windows-Container unter Windows

![ ](https://heise.cloudimg.io/width/900/q65.png-lossy-65.webp-lossy-65.foil1/_www-heise-de_/select/ct/2018/5/1519616862422776/contentimages/image-1518182492265127.jpg)

Als Gastgeber für Windows-Container brauchen Sie einen Windows Server (aktuell 2022 oder 2025).

Microsoft stellt ein PowerShell-Skript bereit, das die Container-Funktion von Windows aktiviert und Docker CE (die Community-Edition aus dem Moby-Projekt) installiert. In einer PowerShell mit Administratorrechten:

```powershell
Invoke-WebRequest -UseBasicParsing "https://raw.githubusercontent.com/microsoft/Windows-Containers/Main/helpful_tools/Install-DockerCE/install-docker-ce.ps1" -o install-docker-ce.ps1
.\install-docker-ce.ps1
```

Das Skript startet den Server anschließend neu. Die aktuelle Anleitung finden Sie bei [Microsoft](https://learn.microsoft.com/de-de/virtualization/windowscontainers/quick-start/set-up-environment).

Die Befehle aus der  Linux-Welt funktionieren ebenfalls. Prüfen Sie die Funktion des Docker Daemons:

```
docker ps
```

## Ein Image finden

Unter Windows ist die Trennung zwischen Kernel und Userland nicht so sauber wie unter Linux. Deshalb muss man beim Wählen des Basis-Images genau aufpassen.

Grundsätzlich gibt es zwei (relevante) Basis-Images:

* [mcr.microsoft.com/windows/nanoserver](https://hub.docker.com/_/microsoft-windows-nanoserver) (~100 MByte)
* [mcr.microsoft.com/windows/servercore](https://hub.docker.com/_/microsoft-windows-servercore) (~2 GByte)

Entscheidend ist die Wahl des Tags. Der Tag muss zum Kernel des Gastgebers passen. Es gibt Tags, die an die Long-Term-Servicing-Versionen von Windows Server angepasst sind:

* mcr.microsoft.com/windows/servercore:ltsc2025
* mcr.microsoft.com/windows/servercore:ltsc2022
* mcr.microsoft.com/windows/nanoserver:ltsc2025
* mcr.microsoft.com/windows/nanoserver:ltsc2022

Ein Server 2025 führt also Images mit `ltsc2025` direkt aus. Passt die Version nicht, kann Docker unter Windows Hyper-V zur Isolierung einsetzen. Dann läuft der Container in einer kleinen VM mit eigenem Kernel:

```
docker run --isolation=hyperv mcr.microsoft.com/windows/nanoserver:ltsc2022
```

Die komplette Auflistung, bis wann welche Basis-Images unterstützt werden, [finden Sie bei Microsoft](https://learn.microsoft.com/de-de/virtualization/windowscontainers/deploy-containers/base-image-lifecycle).


### Nützliche Images aus der Windows-Welt

Bei Windows-Containern geht es meist um Projekte aus den Themenbereichen IIS und ASP.NET. Für solche Projekte müssen Sie nicht beim nackten Nanoserver beginnen. Stattdessen nutzen Sie Images, die Microsoft für diese Zwecke bereits vorbereitet hat:

* [IIS](https://hub.docker.com/_/microsoft-windows-servercore-iis)
* [ASP.NET (mit IIS)](https://hub.docker.com/_/microsoft-dotnet-framework-aspnet)

## Microsofts Sicht auf die Dinge

Eine Anekdote am Rande: In einem Gespräch mit Corey Sanders, Corporate Vice President für Azure bei Microsoft, ging es auch um die Bedeutung von Windows-Containern. Microsofts Meinung zum Thema:

"Windows-Container sind für Legacy-Anwendungen! Wenn Sie eine neue Anwendung planen, nehmen Sie Linux!"

Auch klassische Windows-Server-Software wie den *SQL Server* gibt es als Linux-Abbild, direkt von Microsoft:

* [mcr.microsoft.com/mssql/server](https://hub.docker.com/_/microsoft-mssql-server) (basiert auf Ubuntu)