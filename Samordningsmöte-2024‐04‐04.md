# Agenda

* Välkomna
* Rapporter
  * [Patient](https://github.com/orgs/HL7Sweden/projects/4)
  * [Organization](https://github.com/orgs/HL7Sweden/projects/3)
  * [Uppmärksamhetsinformation](https://github.com/orgs/HL7Sweden/projects/6)
  * TA-gruppen
  * Andra rapporter?
* Nya arbetsgrupper
  * Medication
* Ärenden utan arbetsgrupper - behov av "redaktionskommitté"
* På gång
  * [Sparked](https://confluence.csiro.au/display/FHIR/SPARKED+-+AU+FHIR+Accelerator)
  * [FHIR Fagforum](https://hl7norway.github.io/best-practice/docs/FHIR-faglig-forum/)
* Övrigt

# Minnesanteckningar

## Rapporter

### TA-gruppen

TA-gruppen har lagt till github-projekt motsvarande de befintliga arbetsgrupperna [Patient](https://github.com/orgs/HL7Sweden/projects/4), [Organization](https://github.com/orgs/HL7Sweden/projects/3)och [Uppmärksamhetsinformation](https://github.com/orgs/HL7Sweden/projects/6). Sammankallande för resp. arbetsgrupp tilldelas admin-behörighet bl. a. så att ärenden kan sorteras in under projektet.

Minnesanteckningar för arbetsgrupperna kan med fördel skrivas under resp. ärende.

TA-gruppen genomförde en ändring i basprofilernas koppling till undermoduler för att lösa ett problem i byggprocessen.

### Patient

Uppgifter har fördelats inom arbetsgruppen för att avgöra om det finns tekniska hinder för reguljära uttryck för person-/organisationsnummer/etc., om nuvarande profilering fortfarande stämmer överens med Ineras PU-tjänst. Fler exempel-instanser ska läggas till. [QA-rapporten](https://build.fhir.org/ig/HL7Sweden/basprofiler-r4/qa.html) ska gås igenom för att identifiera fler ärenden för arbetsgruppen.

### Organzation

Befintliga ärenden har gåtts igenom. Rörande Organization.type finns samstämmighet i gruppen kring att nuvarande bindning till HSAVerksamhetskod kan behöva ses över, bl. a. enligt förslag från [Common Profile-gruppen](https://commonprofiles.care/fhir/1.0.1/StructureDefinition-OrganizationSEVendorLite.html). Ägarform används av flera intressenter (bl. a. Inera, EHM, SoS med viss variation). För juridisk form ska behov utredas vidare. Ett nytt ärende för alternativ representation av "verksamhetstyp" ska skapas.

### Uppmärksamhetsinformation

Arbetet påbörjas senare i april. Väntar på resultat av remiss om uppmärksamhetsinformation från openEHR.

## Nya arbetsgrupper

En diskussion om omfång och tidplan för arbetsgrupperna fördes. Arbetsgruppernas arbete definieras åtminstone delvis av de "issues" som ligger inom arbetsgruppen/projektet. Tidplan beror till stor del på hur mycket resurser de deltagande organisationerna kan tillföra.

### Medication

En ny arbetsgrupp för Medication-resursen skapas och leds av Mattias Colliander. Ett inledande arbete med omfånget på arbetet kan behövas göras.

### R5

Frågan om en version för FHIR R5 lyftes. Enligt flera källor är det vanligt att man avvaktar införande av R5 och väntar på R6 som förväntas komma tidigast 2026. Finns det organisationer som har behov av basprofiler för R5 får behovet lyftas som ett förslag till en arbetsgrupp.

## Redaktionskommitte

Behov av en "redaktionskommitte" som ska kunna ges mandat att hantera ärenden av teknisk och relativt brådskande natur lyftes från TA-gruppen. Detta rör inte semantiskt innehåll i FHIR-artefakterna som ska hanteras genom att arbetsgrupper tillsätts enligt befintlig process. Ett exempel var problemet med byggprocessen som förelåg (och har förelegat i flera månader) och som löstes av TA-gruppen. Sammanfattningsvis bör ändringar i basprofilernas master-branch alltid föregås av en fråga till Samordningsgruppen. Samordningsmötet kan då vid behov utse någon som genomför förändringen.

## På gång

Under På gång nämndes en kommande presentation av "Sparked", en australiensisk FHIR-accelerator, samt HL7 Norges mötesserie HL7 fagforum. Länkar finns i ovan i agendan.

