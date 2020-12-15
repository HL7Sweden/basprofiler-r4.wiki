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