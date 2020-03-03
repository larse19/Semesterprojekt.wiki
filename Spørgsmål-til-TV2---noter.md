Emil arbejder i en dataafdeling der supplere data ud til resten af huset.

### Nuværende proces
Word eller excel fil med liste af krediteringer af det program bliver sendt på en email til tv2, hvor det bliver bearbejdet og rettelser frem og tilbage. Der er roller der er krediteringsberettiget, som skal betales for og dermed skal vises.
Man må maks vise rulletekster i 30 sekunder efter endt dansk program. De skal være læsbar og alle skal vises, men der er ikke regler for hvor hurtigt.
Til sidst bliver teksterne hardcoded ind i programmet når TV2 har godkendt dem. Det er en meget manuel proces.

API er ude af scope dette semester
En evt. Udvikler er også out of scope

### Aktører
* Producenter -> de der opretter indhold f.eks dem der har lavet badehotellet - kan kun redigere i eget indhold og tilknytte medvirkende personer
* TV2 medarbejder -> systemadministrator, dem med flest rettigheder og skal tildele rettigheder og adgangskontrol til producenter. (Skal kunne fjerne rettigheder for fyrede producenter, hvis han får en mail fra producenten)
* Lydmand eller fotograf for at kunne tilgå information den information der er tilgængelig for dem 
* Ophavsretloven -> Sikre at reglerne bliver overholdt i forhold til krediteringen og de rigtige mennesker for udbetaling af deres penge
* Registrering Danmark -> skal kunne tilgå informationen for at lette deres manuelle arbejdsbyrde (navn og rolle) og så laver de penge til dem der skal have dem.
* Seere -> Skal kunne fremsøge programmer og se hvilke krediteringer der har været på et program

### Hvorfor skal denne proces erstattes
* Rent økonomisk -> der er regler for hvor mange reklamer der må vises i timen. Derfor skal markedsføringsafdelingen finde en løsning hvad man skal gøre med den frigjorte tid. Der kunne evt. Promoveres eget indhold eller for egne kanaler eller TV2 Play
* Alle ville blive kunne krediteret på denne måde, f.eks statister eller lignende, som ikke altid bliver vist på traditionae rulletekster.
* Hurtigt og nemmere at finde rulletekster, som giver en bedre brugeroplevelse.


### Oplysninger der må gemmes
Det er producentens ansvar at få samtykke til ombevaring af informationer om medvirkende.
Navn og rolle er helt basalt bare det der skal være, og det er også lovligt. Hvis f.eks en addresse skal på, så skal der hentes samtykke.

### Sprog på systemet (front-end)
Systemet skal være dansk, kunne være fleresprogrigt, men er nok mere bare “nice to have” og er ikke en prioritering.

### Hvor meget skal systemet skulle håndtere
Minimum 10.000 personer og 15.000 programmer

### Succeskriterie (minimums krav)
* Kunne oprette programmer
* Oprette personer
* Lave tilknytning til -> den her person har været lydmand
* Og så skal man kunne genkalde dataen -> f.eks i badehotellet har de her personer været med og de har disse roller.

### Design
* Rimelige frie rammer for kodeetik og designmanual
* Ikke nogle forventer fra TV2 at det ser ud på en bestemt måde
* Hierarki er ikke et krav, men kunne være en feature. Altså så hovedroller står øverst osv.

### EPG
Skulle bruges for at binde data sammen, f.eks krediterinssystemet med tvtid.dk.
Der bliver sendt krediteringslister (word eller excel filer) til Lone og så sender hun det videre.