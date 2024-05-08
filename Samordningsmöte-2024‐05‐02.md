# Agenda
* Välkomna
* Rapport från arbetsgrupper https://github.com/orgs/HL7Sweden/projects 
* Övriga ärenden kring basprofilerna
* Nya ärenden
  * Arbetsgrupper
* Diskussion/sammanfattning
  * Process för arbetsgrupper, dokumentation
  * Utbildning
* Nästa möte
  * Inte 6 juni...

# Minnesanteckningar

## Rapporter

### Patient

Inga uppdateringar

### Läkemedel

Första mötet har ännu inte hållits, scope för arbetet behöver definieras.

### UMI

Uppstartsmöte [2024-04-25](https://github.com/HL7Sweden/basprofiler-r4/wiki/2024%E2%80%9004%E2%80%9025-UMI-on-FHIR-uppstartsm%C3%B6te). Tjänstekontraktet utgår från v5.1 av UMI, men v6.0 har nyligen publicerats.

UNdersökning av vad andra länder gjort, ffa. Norge.

### Organization

Två uppsättningar ändringar. Medlemmar i samordningsgruppen uppmanas se över ändringarna för att diskutera införlivande av ändringarna vid nästa möte.

1. bindning av Organzation.type till HSAVerksamhetskod är troligtvis fel om man tittar på [exempel-bindningen i resursen](https://hl7.org/fhir/R4/valueset-organization-type.html). Föreslås att flytta kodverket för verksamhetstyp till en relaterad HealthcareService. Ändringen är genomförd i en branch: [GitHub](https://github.com/HL7Sweden/basprofiler-r4/tree/organization-type-binding) [ci-build](https://build.fhir.org/ig/HL7Sweden/basprofiler-r4/branches/organization-type-binding/artifacts.html). 

2. ytterligare element som används i Sverige idag men som saknas i FHIR Organization. Förslaget innehåller 5 extensions:
* en för att beskriva att en organisation är aktiv. Nuvarande element Organization.active har beskrivningen "Whether the organization's record is still in active use". Ett ärende har skapats på [HL7s Jira](https://jira.hl7.org/browse/FHIR-45366).
* en för att beskriva en tidsperiod för vilken organisationen existerar/verkar. Det finns en [standard-extension](https://hl7.org/fhir/R4/extension-organization-period.html). Oklart om standardextensioner behöver läggas till i basprofil (om de inte är obligatoriska, har MS, etc.).
* en beskrivning bakporterad från R5
* ett kodbart värde samt föreslaget kodverk från SCB för ägarkategori. Finns i HSA.
* ett kodbart värde samt föreslaget kodverk från Skatteverket för juridisk form.

Skillnaden mellan ägarkategori och juridisk form är vem/vad som äger organisationen resp. vem/vad organisationen är. Båda uppgifterna finns i ex.vis Företagsregistret. [GitHub](https://github.com/HL7Sweden/basprofiler-r4/tree/organization-additional-elements) [ci-build](https://build.fhir.org/ig/HL7Sweden/basprofiler-r4/branches/organization-additional-elements/StructureDefinition-SEBaseOrganization.html)
