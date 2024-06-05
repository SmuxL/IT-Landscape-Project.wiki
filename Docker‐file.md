
Voorbeeld Docker-file met eenvoudige instructies, zoals het bouwen van een image met een eenvoudige webserver. Je mag hiervoor de Docker-file van het voorbeeldproject gebruiken.
## Wat is een Docker-file?
> Een Docker-file is een tekstbestand dat word gebruikt om Docker Images te bouwen. De instructies van een Docker-file maken elk een aparte laag in de Docker-image. Met dit tekstbestand automatiseer je het bouwen van een Docker-image.

***

## Hoe wordt een Docker-file gebruikt om Docker-images aan te maken?
> Een Docker-file wordt uitgelezen wanner dat het `docker build` commando word uitgevoerd. Het gaat dan stap voor stap elke instructie af die dat in de Docker-file is geschreven. Via deze instructies wordt dan een Docker-image aangemaakt. Deze Docker-image kan dan gebruikt worden op met `docker run` een Docker-container aan te maken.

***

## Voorbeeld van een Docker-file
![Docker file example](https://i.imgur.com/lK8FKLk.png)

> Met deze Docker-file kunnen we nu een Docker-image gaan bouwen met het commando: `docker build -t [FilePath]`

![dd](https://i.imgur.com/gafKH8Z.png)

> Nadat je via de images bijvoorbeeld het `docker run -d -p 80:80 docker/getting-started` commando hebt uitgevoerd. Kan je via de link [http://localhost:8080](http://localhost:8080) naar je lopende container gaan kijken.

![Docker container](https://i.imgur.com/9hCiUEL.png)

***
