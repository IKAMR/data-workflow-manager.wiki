# Fortsett, nullstill eller kjør på nytt

| [← Kjøreprofiler](Avansert-kjoreprofiler-og-deljobber) | [↑ Forsiden](Home) | [↓ Nederst](#videre) | [Feilsoking →](Feilsoking) |
| :---: | :---: | :---: | :---: |

Handlingene nedenfor er forskjellige. **Kontroller riktig JOB-ID og Kjøredetaljer før du velger.** De finnes der kjøretilstanden tillater dem, i Enkel eller Avansert modus.

| Handling | Når brukes den? | Virkning |
| --- | --- | --- |
| **Fortsett jobb** | Én avbrutt/feilet jobb har gyldig gjenopptakelsesgrunnlag | Fortsetter fra lagret markør; allerede fullførte deljobber beholdes |
| **Kjør alle klare** | Én eller flere jobber har status **Klar** | Kjører klare jobber etter tur; fortsetter ikke automatisk en feilet jobb |
| **Fortsett og kjør resterende** | En jobb skal fortsettes, og andre klare jobber gjenstår | Forsøker å fortsette den avbrutte jobben og deretter kjøre gjenværende klare jobber |
| **Nullstill jobb** | Du vil bevisst starte valgt jobb fra begynnelsen | Nullstiller kjørestatus/markør; er ikke sletting av gamle Work-resultater |
| **Kjør kontroll på nytt** | Du ønsker en ny komplett kjøring | Starter kontrollen på nytt etter bekreftelse; undersøk tidligere resultater først |

## Eksempel med tre jobber

Anta at **JOB-001** er *Ferdig*, **JOB-002** har stoppet etter 5 av 17 deljobber og **JOB-003** er *Klar*.

- **Fortsett jobb**: Gjelder bare JOB-002, med oppstart ved den lagrede posisjonen hvis gjenopptakelse er mulig.
- **Kjør alle klare**: Gjelder den klare JOB-003, ikke den feilede JOB-002.
- **Fortsett og kjør resterende**: Er samlet handling når du vil håndtere JOB-002 og deretter JOB-003. JOB-001 skal ikke kjøres om igjen.

Ved ny feil kan samlekjøringen stoppe igjen. Les først **Logg**, kontrollpunkt og Work-tilknytning. At en deljobb er stoppet betyr ikke at intern fremdrift i et eksternt verktøy alltid kan gjenopptas på samme fil.

## Før du nullstiller

1. Kontroller at ingen kjøring pågår.
2. Se hvilken jobb og hvilke deljobber som er fullført.
3. Les bekreftelsen; bruk nullstilling bare når en ny kjøring fra starten faktisk er ønsket.

Hvis målet kun er å **lese resultatene**, velg [Resultatvisninger](Resultatvisninger) i stedet for å kjøre på nytt.

## Videre

| [← Kjøreprofiler](Avansert-kjoreprofiler-og-deljobber) | [↑ Til toppen](#) | [⌂ Temaoversikt](Avansert-brukerveiledning) | [Feilsoking →](Feilsoking) |
| :---: | :---: | :---: | :---: |
