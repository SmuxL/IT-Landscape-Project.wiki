## Stap voor stap van het opstarten van WordPress via Docker
### 1. Zorg dat Docker en Visual Studio Code is geïnstalleerd. 
> Je hebt Docker en Visual Studio Code nodig om jouw project te kunnen opstarten met je CMS. Zorg dat Docker en Visual Studio Code is geïnstalleerd. Als dit al is geïnstalleerd check dan nog even of dat Docker is geupdate naar de laatste versie.

![Downloads](https://i.imgur.com/IuKLLxP.png)

### 2. Maak een map aan waar dat je je project gaat willen in opslagen.
> Maak een map aan waar dat je wilt op je computer. Noem dit bijvoorbeeld **"Wordpress"**.

![Map aanmaken](https://i.imgur.com/JTX3Ncs.png)

### 3. Gebruik Visual Studio Code.
> Open je Visual Studio Code en klik linksboven op **"File"** en vervolgens op **"Open folder"**. Navigeer naar de locatie waar dat je map is aangemaakt en klik op de map. Klik nu vervolgens rechts beneden op **"map selecteren"**.

![VS](https://i.imgur.com/1nKeSM7.png)


### 4. Maak een Docker Compose bestand aan.
> Maak een Docker Compose bestand aan door in je Visual Studio Code Explorer te klikken op **"New File"**. Noem dit bestand **`docker-compose.yml`**. Zet nu alle data dat je wilt in je **"docker-compose.yml** bestand. 

![DC bestand](https://i.imgur.com/dZo0MzV.png)


### 5. Navigeer naar de aangemaakte map.
> Open je opdrachtprompt en navigeer naar je aangemaakte map. Dit kan je doen door het commando `cd <PATH>` te gebruiken. Het **"PATH"** is de pad naar je map. Dit kan je krijgen door naar je verkenner te gaan en te rechterklikken. Je zal de optie **"Als pad kopiëren"** zien staan. Nu is je **"PATH"** gekopieerd naar je klembord.

![CD nav](https://i.imgur.com/plVcP7L.png)

### 6. Start je Docker Compose.
> Na dat je genavigeerd bent naar je map kan je Docker Compose starten. Dit doe je via het commando **`docker-compose up -d`**. Hiermee ga je de containers voor WordPress en MySQL starten.

![Start docker compose](https://i.imgur.com/mG0FBic.png)

### 7. Navigeer naar je localhost.
> Nu dat je de Docker Compose hebt opgestart, open je browser en ga naar **[http://localhost:8000](http://localhost:8000)**.

![Link](https://i.imgur.com/ggYYFDj.png)

### 8. Download Wordpress.
> Als je naar de localhost pagina bent gegaan in je browser zal er een WordPress installatie scherm tevoorschijn komen. Kies de taal dat je wilt gebruiken en klik vervolgens op de **"Continue"** knop. Vervolgens ga je naar de volgende pagina van het installatie proces worden verwezen. Hier moet je de **Site Title, Username, Password en Email** ingeven die dat je wilt gaan gebruiken. Als je dit allemaal hebt ingevuld klik dan vervolgens op de **"Install WordPress"** knop. Nu is je WordPress geïnstalleerd. 

![Lang](https://i.imgur.com/SSX6E10.png)
![Info entry](https://i.imgur.com/SN8tYqo.png)

### 9. Log je in.
> Nu dat WordPress geïnstalleerd is komt er een venster tevoorschijn. Hier komt je **"Username en Password"** te staan. Klik vervolgens op de **"Log in"** knop. Vervolgens komt er een inlog venster. Geef hier je **Username en Password** in en klik op de **"Log in"** knop.

![Log in knop](https://i.imgur.com/iKdkfCs.png)
![Log in knop 2](https://i.imgur.com/B8O2jfE.png)

### 10. Dashboard
> Je bent nu ingelogd op je WordPress pagina. Je ziet nu een Dashboard staan. Nu is je WordPress volledig opgestart met Docker.

![Dashboard](https://i.imgur.com/upLAiQh.png)

***
## Waar kan je hulp vinden als je problemen ondervindt bij het opstartproces?
> * [Dev.to](https://dev.to/lampewebdev/how-to-get-wordpress-running-with-docker-4mg6)
> * [Hostinger](https://www.hostinger.com/tutorials/run-docker-wordpress)
> * [DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-docker-compose)
> * [UpCloud](https://upcloud.com/resources/tutorials/wordpress-with-docker)
> * [Traversy Media - Youtube](https://www.youtube.com/watch?v=pYhLEV-sRpY&ab_channel=TraversyMedia)

***
