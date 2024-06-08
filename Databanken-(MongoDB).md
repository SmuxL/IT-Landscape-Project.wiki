## Wat zijn databanken?
> Databanken zijn plaatsen waar dat je digitaal **data georganiseerd kan verzamelen**. Het is makkelijk om ze te **beheren** en **op te vragen**. Tegenwoordig gebruikt elk bedrijf databanken om de gegevens van hun klanten en nog veel meer mee bij te houden.


***
## Wat is een MongoDB?
> MongoDB is een opensource database dat is geschreven in C++. Deze database is gemaakt voor het opslaan van ongestructureerde gegevens en het is document georiënteerd database programma . Het is een NOSQL-database dat bestanden gaat opslaan is een BSON documenten. Dit zijn JSON documenten die dan in het binair zijn.

***
## Stap voor stap het opzetten en beheren van een MongoDB met Docker Compose.
### 1. Installatie van Docker Desktop en MongoDB Compass.
> We gaan gebruik maken van Docker en Docker Compose. Als je Docker Desktop installeert word Docker Compose automatisch mee gedownload. Je gaat MongoDB Compass moeten downloaden om met je MongoDB te verbinden. 
>* Download Docker Desktop voor **Windows** [hier](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe).
>* Download Docker Desktop voor **macOS** [hier](https://desktop.docker.com/mac/main/arm64/Docker.dmg?utm_source=docker&utm_medium=webreferral&utm_campaign=dd-smartbutton&utm_location=module).
>* Download MongoDB Compass voor **Windows** [hier](https://downloads.mongodb.com/compass/mongodb-compass-1.43.0-win32-x64.exe).
>* Download MongoDB Compass voor **macOS** [https://downloads.mongodb.com/compass/mongodb-compass-1.43.0-darwin-x64.dmg](hier).

### 2. Maak een map aan op je computer.
> Maak een map aan op je computer waar dat je wilt dat het word opgeslagen. Noem dit bijvoorbeeld **"MongoDB"**

![MongoMap DB](https://i.imgur.com/Lywh7KJ.png)


### 3. Navigeer naar je aangemaakte map.
> Open je opdrachtprompt en navigeer naar je aangemaakte map. Dit kan je doen door het commando **`cd <PATH>`** te gebruiken. Het **"PATH"** is de pad naar je map. Dit kan je krijgen door naar je verkenner te gaan en te rechterklikken. Je zal de optie **"Als pad kopiëren"** zien staan. Nu is je **"PATH"** gekopieerd naar je klembord.

![CD naar map](https://i.imgur.com/7X9EAPT.png)

### 4. Maak een Docker Compose bestand.
> Nu dat je in de juiste navigatie zit. Maak een Docker Compose bestand aan door het commando **`echo > docker-compose.yml`** Laat je opdrachtprompt nog openstaan voor volgende instructies.

![MAKE DOCKER COMPOSE](https://i.imgur.com/4oiZSBB.png)

### 5. Open je Visual Studio Code
> Klik linksboven op **"File"** en klik vervolgens op **"Open Folder"**. Ga nu naar waar dat je de map hebt opgeslagen en klik op deze map. Klik vervolgens op "Map selecteren". Nu is je map geopend in Visual Studio Code. Open vervolgens je **`docker-compose.yml`** file.

![OPEN VS](https://i.imgur.com/1A3NjIN.png)

### 6. Voeg je code in je `docker-compose.yml` bestand.
> Voeg de nodige data dat je wilt in je **`docker-compose.yml`** bestand toe. 
* **Voorbeeld:**
### ![Voorbeeld docker compose](https://i.imgur.com/i9pqbaI.png)

> * **`Version`** |
> Hier geef je de versie mee van Docker die dat je wilt gebruiken.

> * **`Services`** |
> Hier geef je `mongodb` mee. Zodat Docker weet dat je een mongodb wilt maken.

> * **`image`** |
> Hier geef je mee welke versie van mongo dat je wilt gebruiken.

> * **`Container_name`** |
> Hier geef je de naam in dat je wilt dat je Docker container gaat noemen.

> * **`Environment`** |
> Hier geef je de root username en root password mee.

> * **`Ports`** |
> Hier geef je mee op welke poort dat je wilt dat de host word gehost. 

> * **`Volumes`** |
> Hier geef je de naam van de volume waar je data wilt in op slaan. 


### 7. Maak een map waar dat MongoDB zijn data zal opslaan.
> In je Visual Studio Code Explorer klik op de **"New folder.."** knop. Noem deze map **"data"****.

![new folder](https://i.imgur.com/T403x2H.png)

### 8. Start de MongoDB Docker Container.
> Doe dit aan de hand van het **`docker-compose up -d`** commando. Je maakt nu de containers in de achtergrond. Dit komt omdat omdat je **`-d`** hebt toegevoegd. Dit betekend dat je het in **"detached mode"** uitvoerd. Je kan controleren of je container draait door het **`docker ps`** commando uit te voeren. Dit zal een lijst met al je draaiende containers tonen.

![Start docker container](https://i.imgur.com/3anvbiZ.png)

### 9. Verbind met je mongodb-database
> Verbind met je mongdb database door MongoDB Compass te openen. Geef je mongodb **"URI"** in bij het URI tab. Klik vervolgens op **"Advanced Connection Options"**. Geef hier bij de **"Username"** en **"Password"** tab je gekozen username en password mee. Klik vervolgens op de **"Connect"** knop. Nu ben je verbonden met je mongoDB.

![Connecto to mongodb](https://i.imgur.com/hKZOUgV.png)
![Connected mongo](https://i.imgur.com/CPEnXae.png)

### 10. Voeg data toe aan je tempusers van je admin database.
> Ga links naar de admin database door op **"admin"** te klikken. Ga vervolgens naar je tempusers collection door op **"tempusers"** te klikken. Klik vervolgens op je **"ADD DATA"** knop. Klik dan op **"Insert document"**. Geef wat data in dat je wilt toevoegen.

![Enter ](https://i.imgur.com/hW4VOMJ.png)


### 11. Filteren op specifieke data.
> Nu dat er data in je database zit kan je filteren op specifieke data met query's. Voeg het commando **`{ "age": 35 }`** uit. Nu toont het alleen de mensen met leeftijd van 35.

![filter age](https://i.imgur.com/VTtSioZ.png)


### 12. Je Docker Compose logs zien.
> Je kan je logs zien van je Docker Compose door het commando **`docker-compose logs -f`** uit te voeren.

![Docker logs](https://i.imgur.com/wm3AtuB.png)

### 13. Je MongoDb container stop zetten.
> Je gaat je container stop zetten door het commando **`docker-compose down`** uit te voeren. Nu zou je container gestopt moeten zijn. 

![Stop MongoDB container](https://i.imgur.com/1CDoUDY.png)


***





