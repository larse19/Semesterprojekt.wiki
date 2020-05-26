## Tirsdag - Vejledermøde
**Dato**
26/5-2020

**Referat**
Afsnit 7: metoder og planlægning
* Der skal omstruktureres lidt, da vi har blandet elaboration og kontruktion sammen
* alt teori skal op i vidensgrundlag
* Sammenspil afsnit skal være mere “hvad gør vi” end “hvad gør man”
* Forkort afsnittet, hvis vi mangler sideplads.
* Ikke reflektere over hvordan vi arbejdede, men beskrive hvordan vi gør

Design database:
* Vi beskriver ikke hvorfor databasen er som den er
  * Tankerne bag osv.
  * Det er teknisk set rigtigt det der står, men der kunne godt være mere beskrivelse af vores valg
* Billeder af create statements er ikke så vigtige, men de hjælper fint med at bryde teksten op.
    * Måske for basic
* Hvordan overholder vi referentiel integritet?
* Update_user_role:
  * Den fejler, hvis man ændrer en producer til administrator
  * Vi åbner os for spørgsmål om vores datamodel, ved at vise denne procedure

Design sprint:
* Når vi bruger et begreb, skal vi være sikker på at vi kender dem (singleton pattern)
  * Det med trafik lyder opdigtet
  * Reducerer ikke trafikken, sender bare al trafik gennem samme kanal.
  * Det sikrer mere, at der kun bliver skrevet og læst én ting af gangen.

***

## Tirsdag - Vejledermøde
** Sted: **
Hjemme - Discord

**Dato:**
19/05-2020

**Dagsorden:**
Afsnit til feedback fra Rune, vejledermøde

**Referat:**
Feedback på rapport:
“Det vi skriver er fint”
Klassediagrammet: Vi skal have en figur der viser noget
Det er fint at have en analysemodel
Starten på analysen virker meget kort, der mangler lidt fyld ved verb noun. Tror rune mener at der mangler en rød tråd gennem analyseafsnittet.
Det er vigtigt at få demonstreret for læsere at det har vi styr på og alt er præsenteret for læsere, så der ikke er tvivl om noget som helst. 
Det er vigtigt at vi har figurer, der understøtter teksten vi skriver. F.eks. for iteration 1 og 2. hvordan vi kom frem.

Sidste vejledermøde næste gang. Sidste gang vi kan få feedback på rapport. vi skal være præcise på hvad vi vil have feedback på.

Vi skal være opmærksom på UI design, ikke begrunde så meget i rapporten, måske i process.

Finde ud af video afl. gennem Lone. Dato: 15. Juni 2020.


## Tirsdag - Vejledermøde
** Sted: **
Hjemme - Discord

**Dato:**
05/05-2020

**Dagsorden:**
Afsnit til feedback fra Rune, vejledermøde

**Referat:**
Feedback på rapport:
Afgrænsningen i indledningen: 
Passe på med at komme til at lyde postulerende (ikke alt for galt i afgrænsningen, men stadig) 
Lidt for brede generaliseringer, mangler kildeangivelser.
De ting vi afgrænser, underbygge med et længere svar – eller lade være med at gå direkte i mod det case udbyderen har bedt om (er op til os selv). 
Skær notifikationer fra, få lavet så vores business case belyser det ikke er centralt for projektet, så er det fint. 
Ellers er det fint skåret fra.
Tænk over at vi ikke risikerer at lave design beslutninger i en afgrænsning. Skal kun skære ting fra, skal ikke beskrive hvordan ting bliver løst.

Design afsnit:
Punkt 10.1 vi forklarer ikke argumenterne for det. Det er rigtigt, men vi skal begrunde det ordentligt. 

3-lagsarkitektur – hvad styrker er der i det? Grundlaget for vores valg. Få det til at lyde velovervejet (fake it to you make it ;)) Det er et krav til projektet, så derfor lægger vores design sig op ad dette, but why?

Database afsnit er fint, husk at have begrundelse med.
Opdeling af iterationer – fint, således man kan se fremgang.
Resume af vores steps undervejs, men igen begrundelse.
Ræsonnement af vores designbeslutninger er VIGTIGT.

Overall:
Fin struktur umiddelbart.
Fraråde decideret viderudvikling af kode efter d.15 – hvad er benefit for ændringen? Hvis demo er fint. Spar tiden evt. og brug den på noget andet og bedre.
Vurdering af vores applikation, vi har valgt at gøre sådan her pga. 
Hvad giver værdi, hvad giver ikke værdi for vores projekt?

***

## Tirsdag - Vejledermøde
** Sted: **
Hjemme - Discord

**Dato:**
28/04-2020

**Dagsorden:**
Analyse og design, vejledermøde

**Referat:**
Tirsdag 28/3-2020
Hvad har vi lavet siden sidst:
Design klassediagram:
Referencer mellem klasser på tværs af lag
Evt. Pakker i pakker (pakke med alle klasse i domain, der omhandler søgning, f.eks)

Dato for aflevering: Kode og rapport skal begge afleveres 29/05. Sprint 2 afsluttes 15/05.
Kode skulle helst være færdig d. 15. Hængepartier kan godt laves efter, men de 2 uger efter d. 15. skal primært være rapport.

Omfang af rapport: 35-50 sider

Feedback fra iteration 1:
Vi skal mere specifikke i hvilken del af rapporten, vi vil have feedback på. Det kan være evt. ændringer, eller ting vi er i tvivl om. 

***

## Tirsdag- Projektarbejde
**Sted:**
Hjemme - Discord

**Dato:**
21/04-2020

**Dagsorden:**
Poster Session

**Referat:**
Ser fint ud, skal nok finpudses. Fuldendt, færdig testet version, mindrebrugsmønstrer der bliver efter implementeret. Er der blevet gjort nogen tanker ifht hvad vi forventer at kunne nå ifht sprintlog 
Backlog nået, det jo positivt. Hvordan ser vi vejen videre? Vi har ikke lavet specifik backlog til næste sprint, vi er begyndt at se på styling ifht CSS. Ser 2. iteration overkommelig ud? Ja, det synes vi.
Start doing – stop doing – continue doing. Problemer vi har pt? Hvorfor har vi dem? Hvad skal vi finde ud af.
Hvordan har vi oplevet arbejdet med analyse & design? Meget opdelt, men fint. 
Rune tror vi vil blive glad for når sprinten afslutter at vi holder en retrospektive. Han tror vi vil blive glad for at have dem i rå tekst form, så rapporten holdes nærværende.
Vi skal have estimeret rigeligt tid til CCS & Styling.
Næste vejledermøde foregår på sædvanligt format. 
Der er general følelse af at vi har nogenlunde styr på tingene. 
Reference liste – autocomplete er hentet fra ”abc…..” Nævn open source-licens.


## Tirsdag- Projektarbejde
**Sted:**
Hjemme - Discord

**Dato:**
14/04-2020

**Forberedelse:**
Det meste af Sprint backlog 1. og ER-diagram

**Dagsorden:**
Sprint backlog 1.

**Referat:**
Vejledermøde 14. april 2020

Hvad har vi lavet siden sidst?
ER: Fortrækker EER-diagram. Romberne, skal være mere klart. Hvis vi er i tvivl, skal vi gå til Jakob i DM.  Vi skal være i stand til at sætte os godt ind i ER- diagrammet nu hvor vi har valgt at lave et. Sørg for at det er ordentlig. Associative entity i EER. 

Nu på tirsdag bliver demo for Rune, om hvordan det er gået for 1. iteration. Artifacter, hvad har vi opnået og lavet. Refleksion over 1. itereation, som skal tages videre til 2. itereration.

Kode og rapport skal afleveres (ikke d. 20 april) men i slutningen af uge 17. Fredag uge 17.

Der skal også lave en analyse og design del. Rent produktionsmål. Det er en del af projektet, som understøtter at det er det rigtige, og at det understøtter vores viden.

Metode, vidensgrundlag, indledning må gerne tages med fra inceptionsdokumentet. Det skal sættes ind i rapporten med mulige ændringer. Indledningen hviler på inceptionsdokumentet, det samme med det andre dele, som indeholder andre ligheder.

Tallene skal gå ned ad, kasserne i systemet er placeret forkert.

3 lags arkitektur
Interfaces skal være separat. Vi kan have en mappe hvor der er interfaces, hvor alle lag kan depende på dem. Der må aldrig være forbindelses op ad i arkitekturen, kun ned ad. Dependencies peger altid nedad, hvis noget skal kendes til noget skal det bo nedenunder.

Dependencies reversion principle SOLID

Vi skal arbejde på ER til design delen, arbejde på analyse og design til rapporten.

På tirsdag d. 21 holder vi projektseminar. Rune kommer med flere informationer senere.


## Tirsdag- Projektarbejde
**Sted:**
Hjemme - Discord

**Dato:**
31/03-2020

**Forberedelse:**

**Dagsorden:**
Lav spørgsmål til TV2 og hjælp andre med at forbedre deres.

Runes møde var rykket frem til 15:30 på Discord.

**Tilstede**
Alle

**Referat:**
Det er fint at starte på at programmere, hvis vi bare prototyper lidt her i starten. Specielt på de ting vi mener er høj prioritets elementer af systemet. 

Begynd muligvis at få startet på UI for, så man har et sted at arbejde ud fra.

Gå videre fra sekvensdiagrammer.

Muligvis udnytte flere klasser (repositories) til at håndtere forskellige informationer fra databasen, i stedet for en ‘gudeklasse’ til alt.

Have consistent naming af klasser. 

Programmering i påskeferien er god ting :)))

Alle skal være med til at lave produckt backlog og sprint backlog. 

Muligheder for database server hosting:
Amazon
ElephantSQL https://www.elephantsql.com/

Feedback fra inceptionsdokument:
Det er et godt inceptionsdokument.
Ikke exceptionelt, er en smule tyndt på nogle områder. Rune er dog tilfreds. Problemformuleringen fortæller ikke rigtig præcist hvad vi gerne vil arbejde med. 
Meget let forretningsanalyse, kunne godt være længere og have sagt noget mere. 
Aktørmodellen er nærmest overflødig, da den ikke rigtig tilføjer noget værdi til dokumentet. 
Kritiske risici er også tyndt. 
Prioritering er svær at flette sammen med de kritiske risici og MoSCoW for at begrunde vores prioritering. Et skema kunne muligvis godt have været godt her. 

Vi kan godt maile til Rune i ferien, hvis vi har spørgsmål eller skrive til ham om tirsdagen. Ingen reelt discord møde som normalt dog.

Ikke nødvendigvis par programmere, men muligvis have nogle makkere i teams der kan spare med hinanden omkring nogle eventuelle problemer man kan komme ud for. 

## Tirsdag- Projektarbejde
**Sted:**
SDU

**Dato:** 
10/03-2020

**Forberedelse:**


**Dagsorden:**  
Færdiggør (så vidt som muligt):
Brugsmønstermodel - Anders
Domænemodel - Patrick
Kritiske risici - Theis
Prioritering - Otto
Faglig vidensgrundlag - Samuel
Metoder i elaborationsfasen - Lind

15.45 har vi vejledermøde med Rune.

**Tilstede:**
Alle

**Referat:**  
Ryk rundt på brugsmønsterdiagrammet for at formindske pilene og gøre det mere klart for læseseren.

Domain er en grafisk illustration af virkeligheden men den skal ikke med i inceptionsdokumentet. (Den er fra den gamle skole så derfor udfaset).
* Inkludér den på posteren

Fremtidige modeller for projektet:
* Analysemodel
* Klassediagram

Udviklingen i projektet skal prioriteres ud fra risici. Det er f.eks. en kritisk risici at brugeroplevelse er dårlig.
Der skal altså laves en liste over trusler for projektet og lave en Moscow, og på den måde skal vi finde ud af hvad der er vigtigst og hvad vi skal arbejde på.
* Hvad er de største risici for hvor projekt? Kan vi sørge for en optimal brugeroplevelse? Kan vi finde ud af at lave presicion search?
* Hvad er risikoen hvis vi fejler (serverity)? Hvad er sandsynligheden? 

Risici og prioritering skal hjælpe med at finde ud af vores arbejdsliste (fremgangsmåde) for projektet. 
Start gerne med det svære, for det er gerne det vigtigste.

*Husk at indføre en trelags arkitektur i projektet.* 

Postersession skal indeholde:

Kort beskrivelse af vores fokusområde
Brugsmønsterdiagram
Domain
Risiki
Prioritering
Tidsplan
Hvis mere plads, så prop relevante ting fra ind fra inceptionsdokumentet.

(Scrum egner sig ikke pisse godt til uddannelsesinstitutioner ifølge Rune.)

Metodeafsnit

* GitHub
* Scrum
* UP

Skriv hvordan har vi tænkt os at arbejde med disse metoder.


### Opgaver til næste vejledermøde

Udarbejde poster
Færdiggørelse af inceptionsdokument


## Tirsdag- Projektarbejde
**Sted:**
SDU

**Dato:** 
03/03-2020

**Forberedelse:**


**Dagsorden:**  
Spørgesession ved TV2 
Vejledermøde med hurtigt feedback på inceptionsdokumentet 

**Tilstede:**
Alle

**Referat:**  
Vi har haft spørgesession med Emil fra TV2

Vi må afgrænse inden for forskellige områder, hvis det ikke er rentabelt ifølge forretningsanalysen. Vi afdækker med vores forretningsanalyse hvad vi vil udarbejde. “Det skal være begrundet ud fra hvad vi lærer fra vores forretningsanalyse.”
To former for afgrænsninger, først rammer for projektet, bagefter fokusområdet. Det er en øvelse for at lave nogle fokuspunkter.

Systemadministratoren skal kunne det samme som producenterne og seerne, kan evt. visualiseres med arv i brugsmønsterdiagrammet.

### Opgaver til næste vejledermøde
Udkast til Domain-model skal laves til tirsdag i næste uge, så vi har noget at snakke om inden postersessionen.
Hold fokus på prioritering og risikostyring og hav evt. et udkast med til på næste vejledermøde næste tirsdag.
Vi mødes over Discord fredag for at udarbejde dette.


***
## Onsdag- Projektarbejde
**Sted:**
Discord

**Dato:** 
26/02-2020

**Forberedelse:**


**Dagsorden:**  
Udarbejdelse af kravspecifikation til incepetionsdokumentet  
Spørgsmål til TV2

**Tilstede:**
Alle

**Referat:**  
Vi har arbejdet på vores inceptionsdokument, lavet kravspecifikation og spørgsmål til mødet med TV2.

***
## Tirsdag- Projektarbejde
**Sted:**
Ø29-609-3

**Dato:** 
25/02-2020

**Forberedelse:**


**Dagsorden:**  
Udarbejdelse af indledningen til incepetionsdokumentet

**Tilstede:**
Alle

**Referat:**  
Vi fik udarbejdet en problemanalyse, afgrænset den og lavet en problemformulering.

***
## Onsdag - Projektarbejde
**Sted:**
Discord

**Dato:** 
19/02-2020

**Forberedelse:**


**Dagsorden:**  
Projektforslag

**Tilstede:**
Alle

**Referat:**  
Vi har lavet projektforslaget færdig

***
## Tirsdag - Projektarbejde
**Sted:**
Lokale: Ø29-508a-3

**Dato:** 
18/02-2020

**Forberedelse:**


**Dagsorden:**  
Projektforslag

**Tilstede:**
Alle

**Referat:**

### Generelt
Husk altid Runes 3 punkter på hvert vejledermøde.
* Hvad har i lavet siden sidst?
* Hvordan går det?
* Hvad er planen til næste gang?

### Feedback på gruppe- og vejlederaftaler
* Der er en projektdag ud over tirsdag, husk den. (Gruppe kontrakten) f.eks i morgen onsdag 19/2.
* Husk ikke at der kun er én “gatekeeper” der laver review på GitHub. (Altså en person har alt ansvar og magt)
* Gruppekontrakt og vejlederaftale ellers godkendt.
* GSE (journal) skal laves som gruppe -> Kan tilføres til gruppekontrakten.

### Feedback på projektforslag
* Skriv hvad vi vil arbejde med i ren tekst og ikke i punktopstilling, hvor det ikke er nok formuleret.
* “Snit projektforslaget lidt mere til” så vi har noget at lave use cases på.
**F.eks fokusere lidt mere på brugervenlighed eller autocompletion bagefter, selve “opgaven” er løst. Altså man kan fremstille, søge, redigere. osv.
* Problemanalysefasen er egentlig bare indledningen til inceptions-dokumentet.
* Lav et mindre specifik og snerver  projektforslag, fordi det er for tidligt.
* Det vi ikke skærer fra, forventes det at vi har med i analysearbejdet. Så tilpas scopet for projektet.
* Uddyb problemstilling, og send til Rune inden ugen er omme (senest søndag middag).

### Inceptions-fasen
Problemanalysefasen er mere teknisk i dette projekt (ikke så meget vidensindsamling)
Altså vi skal istedet bruge use-case modeller, domæneanalyse osv.

### TV2 (3 marts - skal sendes i uge 9)
* Spørgsmål til problemdomænet (domæne er det andre er gode til) 
* F.eks “Er administrator en uden for organisationen TV2?”

***
## Tirsdag - Projektarbejde
**Dato:** 11/02-2020

**Sted:** Ø20-508-1

**Forberedelse:**  
 

**Dagsorden:**  
 Gennemlæsning af projektcase og udkast til projektforslag, samt første vejledermøde

**Tilstede:**  Anders, Samuel, Theis, Patrick, Christian

**Referat:**  
 * Belbins teamroller:
  Sammensætning af gruppen er vigtigt
  Vi skal trænes i at sammensætte grupper ud fra profiler
  En måde at belyse fokusområder, svage og stærke sider af projektet
  Selvvurdering, selvreflekterende

 * Hvad skal sendes til næste uge?
  Samarbejdsaftale sendes til vejleder søndag inden kl. 12:00 samt indkaldelse til møde
  Hvis vi har noget skal det udarbejdes til inden fredag

 * 3 punkter til vejledermøder
  Hvad har vi lavet siden sidste møde?
  Hvordan har vi det i gruppen?
  Hvad skal vi nå til næste gang?

 * Projektforslag til tirsdag d. 18 februar 
  Færdig til næste uge. Indramning for vores projekt
  Inceptionen i næste uge, formelle analyse arbejde

 * Casen
  Vi skal vælge noget vi vil arbejde med og noget vi gerne vil undgå, et område vi skal vælge at arbejde med ud fra et 
  større billede af det hele. Et projekt fokus.
  Afgrænsning skal beskrive fokuset nøje. Hvad er vores fokusområde, og hvad vælger vi ikke at arbejde med.
  Vores system skal kunne servicerer mange andre end TV2, så det skal være bulletproof 100% forfinet.
  paradigme REST er en måde at udstille data
  EGB skal vi ikke lave MEN, kommer an på fokus
  Analyse case og design case som TV2 er interesseret i
  Rune vil blive meget fornærmet hvis vi bruger “tid” som en undskyldning for hvad som helst.



***
## Tirsdag - Projektarbejde
**Sted:** Gruppelokale

**Dato:** 04/02-2020

**Forberedelse:**  
  Gruppedannelse

**Dagsorden:**  
  Udarbejdelse af gruppekontrakt og vejlederaftale

**Tilstede:**  Alle

**Referat:**  
 Vi gennemgik hver gruppemedlems tidligere kontrakter, og udarbejdede nogle nye baseret på de ting, der fungerede godt fra hver af dem.
