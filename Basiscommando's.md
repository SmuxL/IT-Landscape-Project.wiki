## Overzicht van wat basiscommando's voor Docker.

### `Docker run`
Dit is een van de meest gebruikte Docker commando's. Met deze commando kan je containers maken en starten. Het biedt veel opties aan om je container te configureren exact naar hoe je dat wilt. 

**Basis syntax:**
>**`docker run [OPTIONS] IMAGE [COMMAND] [ARG...]`**

> ****Options****
> * Dit is een optionele parameter waar dat je het gedrag van je container mee kan specifiëren.

> ****Image****
> * Bij deze parameter geef je de naam van de Docker Image die je wilt gebruiken om je container mee te starten.

> ****Command****
> * Bij deze parameter geef je het commando dat je wilt uitvoeren in de container. 

> ****Arg****
> * Bij deze parameter geef je eventuele argumenten die dat je aan je commando's wilt doorgeven.

![Docker run ](https://i.imgur.com/M9pw6Vm.png)

***

### `Docker build`
Dit commando word gebruikt om een Docker Image te maken. Het leest de instructies uit de Dockerfile en bouwt hiermee de Image op.

**Basis syntax:**
>**`docker build [OPTIONS] PATH | URL | -`**

> ****Options****
> * Dit is een optionele parameter waar dat je opties kan meegeven om het build proces aan te passen.

> ****Path****
> * Bij deze parameter geef je de directory waar dat je Dockerfile zich bevindt.

> ****Url****
> * Bij deze parameter geef je een link naar een GitHub repository waar een Dockerfile in staat. 

>  ****-****
> * Deze parameter zorgt dat het de Dockerfile uitleest vanuit de standaardinvoer.

![Docker build](https://i.imgur.com/KwZmRl9.png)
***

### `Docker ps`
Via dit commando kan je een lijst te zien krijgen over de draaiende Docker containers op je computer.

**Basis syntax:**
>**``docker ps [OPTIONS]``**

> ****Options****
> * Dit is om te specifiëren welke containers of hoe dat je ze wilt zien.

![Docker ps](https://i.imgur.com/4UfVr4U.png)
***

### `Docker images`
TEKST

**Basis syntax:**
>**``docker images [OPTIONS] [REPOSITORY[:TAG]]``

> ****Options****
> * Dit is een optionele parameter waar dat je de uitvoer van het commando mee kan aanpassen en filteren.

> ****Repository****
> * Bij deze parameter geef je de naam van waar dat je Docker Images zijn opgeslagen.

> ****:Tag****
> * Bij deze parameter geef je de versie of specifieke variant van de Docker Image mee.

![Docker ps](https://i.imgur.com/1abBlnD.png)

***
