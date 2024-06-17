# Deltagare


# Agenda
* Kolla på Thomas IG-utkast och mappning till resurser för de olika grupper av uppmärksamhetsinformation
* Kolla på Claudias mappning till Flag (diskutera bl.a. vad vi ska sätta under Flag.category? Huvudgrupp eller undergrupp för uppmärksamhetsinformation?)
* Återkoppling från Daniel gällande status i arbetet med ISO
* Kolla på Rikards powerpoint kring användningsfall
* Matthias återkopplar kring möjlighet att få tillgång till en Confluence-yta
* Diskutera övriga frågor (Ska vi kunna använda SEBasePatient direkt eller ta fram en egen? Vad ska vi sätta under Subject?)


# Anteckningar
* Kollat på Thomas IG-utkast [och mappning till resurser för de olika grupper av uppmärksamhetsinformation](http://alertinformation.fhir.siltbergconsulting.se/)
* Kollat på Claudias mappning till Flag samt Thomas påbörjat mappning till resurser för de olika UMI-grupper (som kan användas under supporting info) Diskuterat att beskrivning beslut för särskild vårdrutin inte kan hanteras direkt under FLag. Frågan om varför den beskrivningen behövs. Behövs för att det som skickas under kod inte ger hela bilden. Diskuterat att Snomed-koder under beslut för särskild vårdrutin inte speglar hela innebörden av motsvarande innehåll i kolumn A. Frågan är hur detta ska hanteras vid informationsöverföring. 
* Kollat på Rikards powerpoint kring användningsfall: 
Usecase 1: ange UMI i ett system, visa upp detta UMI i ett annat system.
Usecase 2: ange att en viss UMI inte längre gäller i ett system, visa upp korrekt bild i ett annat system.
Usecase 3: användaren av NPÖ bör se en vy med viss UMI (men kanske inte all? Kan det vara så vid exempelvis kommunal hälso- och sjukvård??)
Usecase 4: NLL ger möjlighet till samlad vy över läkemedel, hur hämtar lokala systemet analogt UMI för att visa den informationen lokalt?
Usecase 5: all UMI ska tryckas på användaren i varje läge utan att behöva logga in särskilt och leta efter informationen (eftersom ingen referensgrupp kunnat säga att UMI kan kontextavgränsas utan allt i UMI-specifikationen är viktigt jämt)





* Kvar att göra: skapa supporting info för alla UMI-grupper, skapa FHIR-urval för alla UMI-urval


# Att göra
* Kolla med Daniel, Petur var vi kan lägga upp materialet i GitHub, eget repo? 