# Deltagare
Rikard Lövström, David Wetterbro, Thomas Siltberg, Ann-Sofie Avindell, Claudia Ehrentraut

# Anteckningar
* Daniel Karlsson meddelar att han har haft kontakt med Rob Hausam och att arbetet med IPS (International Patient Summary) just nu kommit in på att hitta struktur för Alert-delen i IPS, så det finns all anledning för oss att bidra in i det arbetet.Våra norska kollegor Bent Larsen och Eirik Arnesen deltar gärna i kontakterna med Rob Hausam och IPS: [bent.asgeir.larsen@nhn.no](mailto:bent.asgeir.larsen@nhn.no), [eirik.nikolai.arnesen@legeforeningen.no](mailto:eirik.nikolai.arnesen@legeforeningen.no)
* Ny version av SoS informationsspecifikation finns, dvs. 6.0. Det är främst småändringar som har gjorts jämfört med version 5.1 (utifrån bl.a. input från Inera, samt tillägg av några nya koder)
* Claudia kommer presentera arbete med UMI och FHIR, resp. openEHR på Socialstyrelsens referensgruppsmöte den 28 maj, skickar ut presentationen till den här gruppen inför mötet.
* Kollat på Claudias sammanställning över profiler som Norge använder, urifrån https://utviklerportal.nhn.no/informasjonstjenester/kritisk-informasjon/kritisk-info-fhir-api/hit-critical-information/docs/fhir-resources/fhir-profilesmd/: AllergyIntolerance, Condition, Procedure, DeviceUseStatement (DeviceUsage), Consent, Flag, Device, se bifogad bild
![FHIR resurser UMI - sammanstälning Claudia utifrån Norges IG](https://github.com/HL7Sweden/basprofiler-r4/assets/77503664/d7cee43d-1010-46fb-b3c8-c4dacb137701)

* Kollat på Thomas utredning över relevanta profiler utifrån tjänstekontraktets informationsspecifikation, se bifogad bild
![FHIR resurser UMI - sammanstälning Thomas](https://github.com/HL7Sweden/basprofiler-r4/assets/77503664/ff69478c-d7eb-4138-a4f1-4174097f3b2c)
* Diskussion om resursen Flag skulle kunna användas för samtliga typer av uppmärksamhetsinformation?
* Enligt David är de flesta "Särskilda vårdrutiner" uttryckta som procedurer i Snomed CT, men enligt Rikard oklart vad vi ska göra med dem 
* Diskuterat användningsfall: (1) överföra dokumenterad uppmärksamhetsinformation mellan två system, (2) övergripande uppmärksamhetsinformation till NPÖ


# Att göra
* Claudia bokar nytt möte
* Definierar användningsfallen på nästa möte
* Claudia skickar ut presentationen om UMI och FHIR till den här gruppen inför referensgruppsmötet 