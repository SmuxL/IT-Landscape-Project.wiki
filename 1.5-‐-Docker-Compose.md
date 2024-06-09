Introductie tot Docker Compose en hoe het wordt gebruikt om meerdere Docker-containers te beheren.
Voorbeeld van een eenvoudig docker-compose.yml-bestand voor het opzetten van een omgeving met meerdere services. Je mag hiervoor het docker-compose.yml bestand gebruiken van het voorbeeldproject.

## Wat is Docker Compose?
>Docker compose is een handige tool dat word gebruikt voor het lopen van meerdere containers tegelijk voor een applicatie. Met Docker Compose kan je meerdere Docker containers tegelijk configureren en opzetten.


***
## Hoe word Docker Compose gebruikt om meerde Docker-containers te beheren?
>Door het gebruiken van een **YAML-configuratiebestand** waar dat alle netwerken, volumes en diensten worden gedefinieerd. Met dit configuratiebestand kan Docker Compose het uitlezen en kan je via het opdracht pompt commando's uitvoeren. Commando's zoals `docker-compose up`. Dit commando maakt de containers aan als ze nog niet gemaakt zijn en start ze op.


***
## Voorbeeld van een Docker Compose bestand.
![Docker compose bestand](https://i.imgur.com/AZG4jeK.png)

* **`Version`**
>Hier gaan we geven welke versie Docker Compose bestand dat we gaan gebruiken.

* **`Services`**
>Hier definieer je de containers die dat deel uitmaken van je omgeving.

* **`Web`**
>Hier definieer je welke soort webserver je wilt en op welke localhost poort je dit wilt draaien.

* **`Db`**
>Hier definieer je welke soort database je gaat gebruiken en definieer je de user en wachtwoord.

***
