# Inleiding tot MongoDB

MongoDB is een NoSQL database. Dit wil zeggen dat het niet data opslaat in een relationele database met tabellen. In het geval van MongoDB wordt de data opgeslaan a.h.v. 'documenten'. De inhoud van zo'n document heeft veel weg van een JSON-object, maar is technisch gezien een BSON (Binary JSON) bestand. BSON ondersteunt meer data types dan JSON.

Documenten zijn schema-loos, je hoeft dus niet velden vooraf te definiëren zoals in een relationele databank. Dit betekent dat elk document in dezelfde collectie verschillende velden kan hebben en dat je nieuwe velden kan toevoegen zonder bestaande documenten aan te passen.

Dit heeft enkele voordelen:

1. Schaalbaar, je kan nieuwe velden toevoegen zonder bestaande data aan te passen.

2. Goed voor ongestructureerde data die niet uniform is.

3. Flexibel, verschillende documenten in dezelfde collectie kunnen verschillende velden hebben.

![image](https://github.com/user-attachments/assets/e6d82977-7c95-4cce-8d5e-f3d4a7cc44f9)

Praktische voorbeelden:

1. Een startup die snelle ontwikkeling wilt