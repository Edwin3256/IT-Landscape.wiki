# Inleiding tot Docker

Docker is software met als doel om andere software te encapsuleren in 'containers'. Deze containers bevatten alles wat nodig is om de software te runnen. De code van de applicatie, de runtime om de applicatie uit te voeren, de dependencies en configuratiebestanden worden allemaal inbegrepen in de container.

Dit brengt enkele voordelen met zich mee:

1. Je kunt het programma draaien zonder enige setup, op eender welke computer. Het enige wat je moet doen is Docker installeren en de container opstarten.

2. De container wordt niet beïnvloed van buitenaf door andere software. Daardoor kun je er zeker van zijn dat de applicatie altijd op dezelfde manier werkt, ongeacht op welke computer of server ze draait.

Naast het snel en betrouwbaar deployen van applicaties wordt Docker concreet gebruikt om verschillende onderdelen van een applicatie te isoleren in ‘microservices’ en om het testen en deployen te automatiseren via pipelines.

![](https://github.com/user-attachments/assets/3ec6b56b-7437-47d7-ab55-c3c41f602a93)

Vóór Docker gebruikten ontwikkelaars voornamelijk virtual machines om hun applicaties te isoleren. Dit nam veel geheugen en opslag in beslag, en het duurde lang om op te starten. De containers van Docker zijn lichter en lossen deze problemen voor een groot deel op. Sinds de lancering van Docker in 2013 is het uitgegroeid tot de industriestandaard op vlak van het isoleren van applicaties. Dit succes werd mede mogelijk gemaakt door de software open-source te lanceren, waardoor het snel door ontwikkelaars werd opgepakt. Bovendien groeide er een grote community, mede dankzij platformen zoals Docker Hub voor het delen van containerimages.

'Docker' op Google Trends:

![](https://github.com/user-attachments/assets/047320c9-664a-4fde-9e4c-12c816b24dab)

# Installatie

**Download Docker Desktop**

Ga naar de officiële website van Docker: [www.docker.com](https://www.docker.com/).
Druk op de knop 'Download Docker Desktop' en kies de juiste download afhankelijk van uw besturingssysteem.

![image](https://github.com/user-attachments/assets/79e7c0ec-c706-4733-a8d5-6f4c2dc1d07b)

**Open het gedownloade .exe-bestand**

Dit kan via uw file system onder downloads, of via de downloads in de browser.

![image](https://github.com/user-attachments/assets/8dbbef86-aa84-4b30-b70c-a5bd93c336cd)

**Volg de installatiewizard**

Laat de standaardopties aanstaan, klik op 'Next' om door te gaan.
Docker zal automatisch de installatie van WSL 2 voorstellen als je dat nog niet hebt. Volg indien nodig de instructies.

![image](https://github.com/user-attachments/assets/e12b2b5c-8d3c-4fa1-8c49-1514de821087)

**Herstart je computer**

Na de installatie kan er gevraagd worden om je computer te herstarten.

**Open Docker Desktop**

Als alles goed verlopen is, is Docker geïnstalleerd en kan je het programma openen via de windows zoekbalk of een shortcut op het bureaublad indien je dit geselecteerd hebt tijdens de installatie.

![image](https://github.com/user-attachments/assets/3d04285c-bfe3-47a2-83fa-73f6dd23a7fa)

# Basiscommando's

**Docker Build**

# Dockerfile

Een Dockerfile is een text file met instructies voor het bouwen van een Docker image. Het is de blauwdruk van een Docker container. 
Een Docker image is een bundel van je code, dependencies, configuratiebestanden... alles wat nodig is om de applicatie te runnen. 

Hier is een voorbeeld van een Dockerfile:

![image](https://github.com/user-attachments/assets/fb864a1d-d251-4512-b17d-51251f5238ba)

**`FROM node:16`**\
Specifieert de base image die je gebruikt, in dit geval is het de base image van node.js v16. De base image is waarop je docker image op verder bouwt. Meestal is het een bestaand besturingssysteem of runtime (bv. node:18, python:3.11, ubuntu).

**`WORKDIR /app`**\
Zet je huidige map (working directory) op '/app'. Hiermee kan je relative paths gebruiken zoals bij het COPY commando. Vanaf nu gaat de Dockerfile alle commando's uitvoeren vanuit deze map.

**`COPY package.json .`** / **`COPY package-lock.json .`**\
Kopieert 'package.json' en 'package-lock.json' van je lokale map naar de working directory in je container ('.'). Je kan in plaats van '.' ook een andere map in de container opgeven.

**`RUN npm install`**\
Deze instructie voert npm install uit binnen het bestandssysteem van de container en haalt de dependencies van je project op.

**`COPY main.js`**\
Kopieert de source code van je applicatie naar de container.

**`ENTRYPOINT ["node"]`**\
Bepaalt welk programma opstart wanneer je een container creëert.

**`CMD ["main.js"]`**\
Dit geeft een argument mee aan het ENTRYPOINT commando. Zodra de container is opgestart wordt dit commando uitgevoerd: 'node main.js'.

# Docker Compose
Het kan handig zijn om je applicatie op te delen in meerdere containers (Bv. een container voor een webserver en een container voor een database). Zo kun je bepaalde onderdelen van je applicatie herbruiken en heb je separation of concerns. 

Bij applicaties die meerdere containers parallel runnen, gebruiken we Docker Compose. Met Docker Compose kun je eenvoudig de verschillende containers beheren en opstarten. In een docker-compose.yaml bestand geef je aan welke containers, netwerken en opslag de applicatie gebruikt.

![image](https://github.com/user-attachments/assets/b497b8e1-b425-43f9-82e7-432af29aaa06)

Voor elke container in je applicatie beschrijf je een 'service' in het .yaml bestand. Deze service bevat onder andere de image van de container en andere informatie zoals de relatie met andere containers en volumes. Je kan ook aangeven welke container afhankelijk is van een andere container, zo worden ze in de juiste volgorde opgestart. De database moet voor de webserver opgestart worden bijvoorbeeld.

'Volumes' zijn een manier om data van de containers op te slaan op het host-systeem. Zodra een container wordt gestopt, gaat normaal alle data verloren, maar een volume geeft aan waar de container de data extern moet opslaan. Je kan een volume gebruiken om bv. de data van een database container op te slaan.

Hier is een voorbeel van een docker-compose.yaml bestand:

![image](https://github.com/user-attachments/assets/195e3519-2332-4b5e-9b7d-e2885d240f5e)

**`version: '3.9'`** staat voor de versie van het Docker Compose file format.

Daaronder worden de services geconfigureert. Bij het starten van Docker Compose wordt voor elke service een container aangemaakt.\
Er zijn 2 services in ons voorbeeld, een webserver **`web`** en een database **`db`**. Bij elke service geef je een image mee.

Bij de **`web`** service configureren we ook een working directory en de poorten via **`ports: "3000:3000"`**. Links is de poort op de host waar je het kan bereiken (3000), rechts is de poort in de container waar je applicatie draait (ook 3000 in dit geval).\
Met **`depends_on: - db`** maken we duidelijk dat **`web`** afhankelijk is van **`db`**, waardoor **`db`** eerder opstart.\
Ten slotte geven we het commando mee dat moet uitgevoerd worden zodra de container is opgestart met **`command: node server.js`**.

Bij de **`db`** service configureren we een **`environment`**. Dit zegt Postgres welke user, paswoord en database hij moet creëren zodra de container is opgestart.\
Dan maken we een volume 'db_data' aan onder **`Volumes`**. Hierbij geven we de map mee binnen de container waar PostreSQL zijn data opslaat. Alles wat wordt opgeslagen in deze map, wordt ook weggeschreven naar **`db_data`**.

Helemaal onderaan worden de volumes gedeclareerd. Zodra je een volume configureert moet je deze hier vermelden zodat Docker Compose er rekening mee kan houden.