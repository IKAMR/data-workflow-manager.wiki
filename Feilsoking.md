# Feilsøking

| [← Fortsett eller nullstill](Fortsett-nullstill-og-kjor-pa-nytt) | [↑ Forsiden](Home) | [↓ Nederst](#videre) | — |
| :---: | :---: | :---: | :---: |

Bruk riktig jobbs **Kjøredetaljer** og **Logg** før du vurderer tiltak. Ikke slett Work eller nullstill en stor jobb ut fra en stillestående fremdriftslinje alene.

| Situasjon | Kontroller først |
| --- | --- |
| **Noark 5-uttrekket blir ikke funnet** | Er Source den faktiske uttrekksroten? Dersom du har valgt `info.xml`, tilhører den samme uttrekk? |
| **Work blir avvist** | Er mappen egen for jobben, utenfor Source, og har den tidligere tilhørt en annen jobb? |
| **Jobben er registrert, men ikke lagret** | Lagre `.n5jobs`; en registrert jobb og lagret jobbliste er forskjellige ting |
| **Arkade 5 CLI er ikke klar** | Test `Arkivverket.Arkade.CLI.exe` under [Setup → Eksterne verktøy](Setup-eksterne-verktoy) |
| **Siegfried er ikke klar** | Finn og test `sf.exe`; kontroller programversjon og PRONOM-signatur |
| **En deljobb tar lang tid** | Les siste faktiske kjørestatus, aktiv operasjon, logg og eventuell fremdrift |
| **Fortsett jobb er utilgjengelig** | Har jobben en gyldig lagret markør, korrekt Work og ingen pågående kjøring? |
| **En flerjobbkjøring stopper** | Hvilken jobb feilet? Gjenstående klare jobber skal ikke vises som fullførte |
| **Jobblisten har `*` i tittelen** | Undersøk om `.n5jobs` er lagret og om lagringsfeil er meldt |
| **Ferdig 100 %, men teknisk `error`** | Gå til [Resultatvisninger](Resultatvisninger); kjøringens fremdrift og kontrollfunn er ulike størrelser |

## Ved feilrapportering

Oppgi DWM-versjon, jobb-ID, hvilket valg du gjorde, forventet og faktisk resultat samt relevant skjermbilde/loggutdrag. **Fjern sensitive opplysninger fra Source, Work og uttrekk før du deler.**

## Videre

| [← Fortsett eller nullstill](Fortsett-nullstill-og-kjor-pa-nytt) | [↑ Til toppen](#) | [⌂ Temaoversikt](Avansert-brukerveiledning) | — |
| :---: | :---: | :---: | :---: |
