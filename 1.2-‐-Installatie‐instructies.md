## Instructies voor het installeren van Docker op verschillende besturingssystemen.
Hier gaan we je stap voor stap uitleggen hoe dat je Docker moet installeren op verschillende besturingssystemen. De besturingssystemen die dat we gaan overlopen zijn:
* Windows
* macOS
* Linux

***

### Installatie instructie voor Windows
>1. Download Docker Desktop via [deze link](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe).
>2. Dubbelklik op de Docker Desktop Installer
>![Foto Desktop Installer](https://i.imgur.com/AIaqPEd.png)
>3. Het vraagt of je wilt dat deze applicatie wijzigingen mag maken in je apparaat. Duw vervolgens op **"Ja"**
>![Installatie ja](https://i.imgur.com/JUgX5ZC.png)
>4. Nu gaat het Docker Desktop installeren.
>![Installer](https://i.imgur.com/LQ8uJwQ.png)
>5. Bij het configuratie venster klik op de **Use WSL 2 instead of Hyper-V (recommended)** knop. (Als je systeem niet goed genoeg is voor WSL 2 dan krijg je deze optie niet).
>![Configuratie pannel](https://i.imgur.com/aMo7xV7.png)
>6. Na de installatie komt dit venster tevoorschijn. Duw op de **Close and Restart** knop.
>![Close & restart](https://i.imgur.com/ksFkvAK.png)
>7. Nadat je computer opnieuw is opgestart. Gaat er een **Service agreement** venster tevoorschijn komen. Klik vervolgens op **Accept**.
>![Terms and service](https://i.imgur.com/7auaVhD.png)
>8. Nu is Docker Desktop volledig geïnstalleerd. 
>9. Controleer vervolgens of het correct is geïnstalleerd door een Command Prompt te openen.
>10. Typ `**docker --version**` en druk op enter. Dit gaat je tonen welke versie van Docker is geïnstalleerd.
>![Docker version](https://i.imgur.com/zCN0C9c.png)
>11. Typ `**docker run hello-world**` Dit gaat een testcontainer downloaden waarmee dat je kan controleren of dat Docker correct werkt.
>![Docker run](https://i.imgur.com/INRv2S3.png)

 
***


### Installatie instructie voor macOS
>1. Download Docker Desktop via [deze link](https://desktop.docker.com/mac/main/arm64/Docker.dmg?utm_source=docker&utm_medium=webreferral&utm_campaign=dd-smartbutton&utm_location=module).
>2. Dubbelklik op het gedownloade Docker DMG bestand.
>3. Sleep het Docker icoon naar de **Applicatie** folder.
>4. Dubbel klik op het Docker icoon in de **Applicatie** folder.
>5. Vervolgens gaat er een **Service agreement** venster tevoorschijn komen. Klik vervolgens op **Accept**.
>6. Klik vervolgens op de **Use recommended settings (Requires password)** knop en voeg een passwoord in.
>7. Klik op de **Finish** knop.
>8. Docker Desktop is nu volledig geïnstalleerd.
>9. Controleer vervolgens of het correct is geïnstalleerd door een Terminal-venster te openen.
>10. We gaan kijken welke versie van Docker is geïnstalleerd.
> * Typ het commando: `**docker --version**` en druk op enter.
>11. We downloaden een testcontainer om te controleren of Docker correct werkt.
> * Typ het commando: `**docker run hello-world**` en druk op enter.


***


### Installatie instructie voor Linux met Ubuntu
>1. We gaan eerst het pakketindex bijwerken.
> * Gebruik het commando: `**sudo apt update**`
>2. Installeer vervolgens de pakketten die nodig zijn om repositories met HTTPS te gebruiken.
> * Gebruik het commando: `**sudo apt install apt-transport-https ca-certificates curl software-properties-common**`
>3. We voegen Docker's GPG-sleutel toe om de repository's te verifiëren.
> * Gebruik het commando: `**curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -**`
>4. Voeg vervolgens Docker repository toe aan je APT-bronnen.
>* Gebruik het commando: `**sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"**`
>5. Werk je pakketindex opnieuw bij zodat Docker aan je APT word toegevoegd.
> * Gebruik het commando: `**sudo apt update**`
>6. Controleer of dat je gebruik maakt van je Docker repositories en niet van je Ubuntu repositories.
> * Gebruik het commando: `**apt-cache policy docker-ce**`
>7. Vervolgens ga je Docker Engine installeren.
> * Gebruik het commando: `**sudo apt install docker-ce**`
>8. Nu gaan we Docker starten en ervoor zorgen dat het automatisch start bij het opstarten van het systeem.
>* Gebruik de commando's: `**sudo systemctl start docker** en **sydo systemctl enable docker**`
>9. Docker is nu volledig geïnstalleerd.
>10. Controleer vervolgens of het correct is geïnstalleerd.
>11. We gaan de versie van Docker controleren.
> * Gebruik het commando: `**docker --version**`
>12. We downloaden een testcontainer om te controleren of Docker correct werkt.
> * Gebruik het commando `**sudo docker run hello-world**`

