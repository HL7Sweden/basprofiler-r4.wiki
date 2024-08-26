# Deltagare
* Rikard, Thomas, Claudia, Daniel
* Eirik Nikolai Arnesen 
* Kjetil Jörgensen DIPS
* Asefeh Johnsen produktägare norsk helsenett (NHN)
* Vidar Methi, norsk helsenett (NHN)

# Agenda
Representanter från Norge är med för att presentera deras FHIR-arbete kring UMI

# Anteckningar
* Vi har tänkt lika i många omgångar och inspirerats men det kan finnas skillnader
* Kritisk information i Norge styrs av förskrift/lagar, till skillnad från UMI-specen i Sverige.
* Norge presenterar profiler de har använt [FHIR-profiles.md - NHN Utviklerportal](https://utviklerportal.nhn.no/informasjonstjenester/kritisk-informasjon/kritisk-info-fhir-api/hit-critical-information/docs/fhir-resources/fhir-profilesmd/) 
* DIPS Arena (journalsystem), det finns en integration till Kjernejournal (Norges NPÖ) där FHIR profiler för kritisk information används, det är DIPS arena som skickar upp kritisk information via Create Alert, (DIPS arena är lokal master) i DIPS arena finns separat modul för kritisk information där man anger kritisk information, sedan behöver man ange journalanteckning separat. Create Alert populeras med information från denna modul. HelseVest använder denna integration, andra regioner gör inte det än.
* Norge använder inte resursen Flag genomgående eftersom det inte går att skicka all relevant kritisk information
* Anger alltid information om HoS personal vem som har skapat eller uppdaterat kritisk information (under extension)
* Det går att se historiken om kritisk information i kjernejournal