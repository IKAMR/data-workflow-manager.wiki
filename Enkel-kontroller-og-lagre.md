# Enkel modus: Velg kontroller og lagre

| [← Uttrekk og Work](Enkel-uttrekk-og-Work) | [↑ Forsiden](Home) | [↓ Nederst](#videre) | [Kjøring og status →](Enkel-kjoring-og-status) |
| :---: | :---: | :---: | :---: |

Åpne **3. Kontroller / kjør**. Fire avkryssinger styrer hvilke hovedkontroller DWM skal kjøre:

| Kontroll | Krever |
| --- | --- |
| **DWM – Noark 5-test og depotrapport** | Bare DWM |
| **Siegfried – PRONOM filidentifikasjon** | Siegfried (`sf.exe`) |
| **Arkade 5 CLI – Noark 5-test** | Arkade 5 CLI |
| **Arkade 5 CLI – PRONOM-analyse** | Arkade 5 CLI |

De to Arkade-kontrollene er uavhengige valg. DWMs direkte Siegfried-analyse er også en egen kjøring. **At boksen er avkrysset betyr ikke at verktøyet er installert.** Dine avkryssinger kan være lagret fra et tidligere oppsett.

## Hvilke avkryssinger skal du bruke?

- **Ingen eksterne verktøy:** Velg bare DWM-kontrollen.
- **Siegfried, men ikke Arkade 5 CLI:** Velg DWM og Siegfried.
- **Arkade 5 CLI, men ikke direkte Siegfried:** Velg DWM og ønsket Arkade-kontroll.
- **Begge:** Velg alle fire dersom du ønsker de separate analysene. Det tar normalt lengre tid.

Se [Setup: Eksterne verktøy](Setup-eksterne-verktoy) hvis du må installere eller teste Arkade 5 CLI eller Siegfried.

**Kjøreprofil...**, **Endre rekkefølge på deljobber...** og **Legg til a7-etterbehandling...** er tilpasninger du vanligvis kan la stå uendret første gang. Valgene for **automatisk åpning av vinduer** styrer visningen, ikke analysene.

## Lagre kontrollen

Etter at Source og Work er valgt, kan status være **«Registrert, ikke kjørt»** og **«Ikke lagret til fil»**. Jobben finnes da i programmet, men ikke i en lagret jobbliste.

Trykk **Lagre** eller **Lagre som...** og opprett en `.n5jobs`-fil, for eksempel:

```text
.../repository_operations/dwm4/a08/jobblister/1525_004_WebSak.n5jobs
```

`.n5jobs` inneholder jobblisten og kontrolloppsettet, **ikke arkivuttrekket**. Etter lagring kan DWM vise at filen **oppdateres automatisk**. Du kan åpne den igjen senere med **Åpne...**.

## Videre

| [← Uttrekk og Work](Enkel-uttrekk-og-Work) | [↑ Til toppen](#) | [⌂ Temaoversikt](Enkel-brukerveiledning) | [Kjøring og status →](Enkel-kjoring-og-status) |
| :---: | :---: | :---: | :---: |
