# 2021-05-04
Närvarande:
* Rikard Lövström
* Anna Rossander
* Päivi Piirainen
* Daniel Karlsson
* Arvid Thunholm (ordförande)
* David Tegel
* Mattias Colliander
* Viktor Een
* Tobias Blomberg
* Viktor Jernelöv (sekreterare)
* Mikael Wintell
* Oskar Thunman

# Agenda
1. **Basprofil Practitioner + PractitionerRole** 

PractitionerRole identifier (issue 20)
Möjligheten att använda HSA-id för detta ändamål är tillagt som alternativ. Blir dock problematiskt då varje PractitionerRole enbart kan referera till 0..1 Practitioner. Lars som fått på sig att utreda frågan är inte med på detta möte.

PractitionerRole code + qualification (issue 19 + 13)
Förslag på hur HSA Befattningskoder ska läggas in i profilen skjuts på tills nästa gång då Lars inte deltar på detta möte.
HOSP, SOSNYK och SKRs yrkeskoder är valbara slicear i Practitioner. SOSNYK och SKRs yrkeskoder läggs även med som slicear i PractitionerRole. 
Ett nytt ärende för hur PractitionerRole.specialty ska användas läggs upp.

2. **Ballotering av patientprofil**
HL7 Sverige positiva till ballotering till HL7 Sveriges medlemmar via hemsidan. Frågan är också lyft till SKRs NSG strukturerad vårdinformation för 
att möjliggöra ögon från regionerna. Även Swedish Medtech är en tänkbar mottagare av balloten. Information kring innehållet i balloten finns på HL7 Sveriges hemsida. Ett fönster på en månad från utskick kommer ges för synpunkter.

3. **Rapport från Encounter-kodverk**
VGR, eHM + Cambio har diskussioner om att statuselementet i resursen är lite tunt. Man arbetar på att ta fram ett förslag på den resursen till HL7 Sveriges styrelse. Information om att arbetet pågår kan publiceras på HL7 Sveriges hemsida. 



# 2021-01-12


Närvarande:
* Arvid Thunholm
* Viktor Jernelöv (till 15:30)
* Kristofer Johansson
* Fredrik Jonson
* Daniel Karlsson (till 15:00)
* Emmeli Gross (till 15:00)
* Elisabeth Vajta Engström
* Rebecka Hansson
* Lars Börjeson
* Katrin Abdulal
* Tobias Blomberg
* Helen Broberg (från 15:00)

# Agenda
1. Genomgång av ärenden på Github
* #12 - Mappings?<br/>
Kan användas som ett sätt att dokumentera profilen på en "lös" nivå. Medför potentiellt problem då man knyter profilen hårt mot den produkt man mappar mot. Om den externa källan man mappar till är en entydig kravställare till innehåll skulle man kunna tänka sig att mappning görs i basprofilen. Något sånt finns inte för Patient. Ärendet stängs därmed.

* #9 - Tilltalsnamn hanteras inte? Dubbelnamn ("Knut-Christer")?<br/>
eHM samt Cambio använder den modell för representation av tilltalsnamn som finns beskriven i ärendet. NLLPatient är profilen på Simplifier som kan användas som mall för att ta fram lösningen för basprofilen. Görs av Arvid och Tobias.

* #10 - Basprofil för Practitioner<br/>
Kandidater för återanvändning från tidigare arbete är:<br/>
-identifier<br/>
-name<br/>
-address<br/>

Element som vi inte har berört tidigare som kan vara relevanta att profilera:<br/>
-qualification<br/>
**Förskrivarkod**, **legitimerade yrkestitlar** och **specialistkompetenser** bör kunna representeras. Yrkeskoder läggs förslagsvis på PractitionerRole när den resursen profileras. Kristofer får i uppgift att sammanställa källor (inklusive URI) för de värdemängder som Socialstyrelsen ansvarar för. Emmeli uppdras att beskriva hur förskrivarkod kopplat till Practitioner i NLL.<br/>
Tobias och Lars läser in sig på Practitioner och PractitionerRole och gör en sammanställning till nästa möte.


* #8 - Bedömning av lösningar för hantering av sekretessmarkering
Intet nytt har skett under ledigheten. Till nästa möte ska Daniel och Tobias kunna presentera förslag på hur lösningen kan implementeras i basprofilen.

* #2 - Patient - enable the use of Swedish ID types in Patient.identifier
En egen profil på Identifier har tagits fram av Arvid för att kunna erbjuda en profilerad datatyp för det behovet. Den inkluderas dock ej i basprofilen för Patient. Ärendet stängs därmed.

2. Övriga frågor

# 2020-12-15


Närvarande:
* Daniel Karlsson
* Torbjörn Dahlin
* Erik Tainio-Lagusson
* Emelie Gross
* Katrin Abdulal
* Tobias Blomberg
* Viktor Jernelöv

# Agenda
1. Genomgång av ärenden på Github
* #12 positivt eller negativt att mappning är hårt kopplad till profilen? Är det bättre att underhålla mappning separat, eller ska mappningar läggas till enbart om de antas vara stabila? Hur sker versionshantering av profiler? EG: bakåtkompatibla ändringar? EHM använder mappningar i profiler för att lägga till termbeskrivningar. Bra, om det finns något att mappa mot. Ska man mappa alla element eller bara några? VJ: mappning på attribut eller resursnivå? EG: ex. mappning från FHIR till tjänstekontrakt behöver ske på attributnivå. TD: ska man mappa bör de vara exekverbara, cf. VTIM-mappningar som var oanvändbara... Mappa på basprofilnivå eller en vidare profilering? EG: på basprofilnivå kanske NI/NIM, tjänstekontrakt kan kräva mappning på underprofiler. TD: olika mappningar relevanta på olika nivåer, ex. NI-mappning endast på viss nivå/vissa profiler, NIM-mappning oftare relevant. --> Identifera användningsfall, ex. stöd för förståelse av profilen, exekverbar mappning, "profil baserad på"/hänsynsmappning.
* #9 EG har tittat på detta och rapporterar. Skatteverket, ett eller två tilltalsnamn med en två-positions-kod. I FHIR: namnen ska komma i den ordning "de skall vara"/"rätt ordning", finns extension för "call name"(?). Flera funktioner: tilltalsnamn, dubbelnamn, ordning på förnamn. Värt besväret att stödja alla dessa fall? EG visade statistik från EHM (de som har e-recept) om hur många som har olika tilltalsnamnskoder. Alternativ: Skriva ihop dubbelnamn som ett namn, ex. "Knut-Christer" är ett namn. Använda EHMs lösning, EG lägger in mer information i ärendet på github.
* #8 sekretessmarkering. Vilseledande rubrik. KA: man kan ha sekretessflagga utan skyddad folkbokföringsadress. Sekretessflagga är viktig för vården. Frågan är diskuterade tidigare i gruppen, dokumenterad i ärendet i github. Föreslås att åter ta upp ärendet efter synpunkter på Zulip. Förslag att ex.vis utöka ValueSet för SecurityLabels med svensk kod för sekretessmarkering, motsvarande Skatteverkets definition.
* #2 LMA vi behöver följa upp om LMA-nummer ska läggas till som ytterligare en slice på identifier.
* #10 identifiera delar som är relevant för profilering, delar där man kan återanvända profilering gjord tidigare (ex.vis HumanName, Address). identifier: HSA-id, ... Relation till PractitionerRole. Samlat grepp på Practitioner (personen) och PractitionerRole (roll/uppdrag i organisation)? EG: börja med Practitioner. 
2. Övriga frågor
* Alla önskar varandra en God Jul och ett Gott Nytt År 