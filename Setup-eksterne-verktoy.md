# Setup: Arkade 5 CLI og Siegfried

| [← Vanlige innstillinger](Setup-arbeidsflyt-og-mapper) | [↑ Forsiden](Home) | [↓ Nederst](#videre) | [Filformatvurdering →](Setup-filformatvurdering) |
| :---: | :---: | :---: | :---: |

Bruk fanen **Eksterne verktøy** når du har valgt kontroller som trenger **Arkade 5 CLI** eller **Siegfried**. Du trenger ikke disse programmene for DWMs egne Noark 5-kontroller.

Åpne **Setup... → Eksterne verktøy**. Hvert verktøy har egen programsti, søk, test og status. Å åpne Setup starter **ikke** en analyse av arkivuttrekket.

## Arkade 5 CLI

DWM kan bruke **Arkade 5 CLI** til to ulike oppgaver: **Noark 5-test** og **PRONOM-analyse**. Vanlig Arkade 5 skrivebordsutgave er ikke en erstatning for CLI-programfilen. Tidligere Arkade-rapporter kan også importeres uten at CLI er installert.

**Installering:** Gå til [Arkade 5 hos Nasjonalarkivet](https://arkade.nasjonalarkivet.no/) og velg nedlasting av **Arkade 5 CLI**. Følg eventuelle krav om identifisering eller kontaktopplysninger på nedlastingssiden. Se også [Nasjonalarkivets installasjonsveiledning](https://docs.arkade.nasjonalarkivet.no/no/latest/Installasjonsveiledning.html).

I DWM velger du programfilen `Arkivverket.Arkade.CLI.exe` med **Bla gjennom...** eller **Finn automatisk**, og bruker **Test CLI / versjon** for å bekrefte at programmet kan kjøres. Testknappen kjører ikke en arkivtest.

**Resultat-undermappe under Work** bestemmer hvor DWM legger Arkade-resultater fra nye kjøringer, for eksempel `arkade5_<ver>`. Endring flytter ikke tidligere lagrede resultater.

## Siegfried (PRONOM)

**Siegfried (`sf.exe`)** brukes av DWM til selvstendig identifikasjon av filformater. Dette er en egen kjøring, adskilt fra Arkade 5s PRONOM-analyse.

**Anbefalt installasjon:** Bruk [SIARD Workflow Manager – nedlastinger](https://github.com/smult/SIARD-Workflow-Manager/releases). Windows-pakken `SIARDManager-<versjon>-win64-komplett.zip` inneholder installerbare komponenter. Åpne SIARD Workflow Manager → **Innstillinger → Programvare og avhengigheter**, og installer eller oppdater Siegfried og PRONOM-signaturene.

Gå så til DWM → **Setup → Eksterne verktøy**, klikk **Finn automatisk** under Siegfried og deretter **Test / versjon**. DWM kan bruke den samme installerte `sf.exe` til egne analyser; SIARD-programmet trenger ikke kjøre samtidig. Hvis automatisk søk ikke finner filen, bruk **Bla gjennom...**.

## Hva betyr knappene og meldingene?

| Felt/knapp | Betydning |
| --- | --- |
| **Bla gjennom...** | Velg programfil manuelt |
| **Finn automatisk** | Forsøk å finne programmet på maskinen |
| **Test CLI / versjon** | Kontroller Arkade 5 CLI og vis status |
| **Test / versjon** | Kontroller Siegfried-versjon og PRONOM-signatur |
| **Lagre** | Lagre valgte programstier og innstillinger |

**«Ikke testet i denne dialogen»** betyr at du ennå ikke har kjørt testen fra dette Setup-vinduet, ikke at verktøyet har feilet. **Funnet programsti er heller ikke det samme som en vellykket test.**

## Videre

| [← Vanlige innstillinger](Setup-arbeidsflyt-og-mapper) | [↑ Til toppen](#) | [⌂ Temaoversikt](Setup) | [Filformatvurdering →](Setup-filformatvurdering) |
| :---: | :---: | :---: | :---: |
