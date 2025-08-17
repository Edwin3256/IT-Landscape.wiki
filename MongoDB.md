# Inleiding tot MongoDB

MongoDB is een NoSQL database. Dit wil zeggen dat het niet data opslaat in een relationele database met tabellen. In het geval van MongoDB wordt de data opgeslaan a.h.v. 'documenten'. De inhoud van zo'n document heeft veel weg van een JSON-object, maar is technisch gezien een BSON (Binary JSON) bestand. BSON ondersteunt meer data types dan JSON.

![image](https://github.com/user-attachments/assets/d5c3556f-ef0b-4493-a748-2153e9518748)

Documenten zijn schema-loos, je hoeft dus niet velden vooraf te definiëren zoals in een relationele databank. Dit betekent dat elk document in dezelfde collectie verschillende velden kan hebben en dat je nieuwe velden kan toevoegen zonder bestaande documenten aan te passen.

Dit heeft enkele voordelen:

1. Schaalbaar, je kan nieuwe velden toevoegen zonder bestaande data aan te passen.

2. Goed voor ongestructureerde data die niet uniform is.

3. Flexibel, verschillende documenten in dezelfde collectie kunnen verschillende velden hebben.

Praktische voorbeelden:

1. Een startup die snelle ontwikkeling wilt, ze hoeven geen database te migreren of zich bezig te houden met de vaste structuur van tabellen.

2. Een app waar profielen verschillende velden hebben, sommigen hebben een profielfoto, sommigen een link naar Instagram of TikTok, en anderen helemaal geen extra info.

3. Het opslaan van grote hoeveelheden sensordata van een IoT apparaat met verschillende datatypes.

# Installatie


