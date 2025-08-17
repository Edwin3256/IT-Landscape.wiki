# Inleiding tot MongoDB

MongoDB is een NoSQL database. Dit wil zeggen dat het niet data opslaat in een relationele database met tabellen. In het geval van MongoDB wordt de data opgeslaan a.h.v. 'documenten'. De inhoud van zo'n document heeft veel weg van een JSON-object, maar is technisch gezien een BSON (Binary JSON) bestand. BSON ondersteunt meer data types dan JSON.

Documenten zijn schema-loos, je hoeft dus niet velden vooraf te definiëren zoals in een relationele databank. Dit betekent dat elk document in dezelfde collectie verschillende velden kan hebben en dat je nieuwe velden kan toevoegen zonder bestaande documenten aan te passen.

Dit heeft enkele voordelen:

1. Schaalbaar, je kan nieuwe velden toevoegen zonder bestaande data aan te passen.

2. Goed voor ongestructureerde data die geen blauwdruk volgt zoals bij een SQL database.

3. Flexibel, het maakt niet uit dat verschillende documenten in dezelfde collectie verschillende velden hebben.