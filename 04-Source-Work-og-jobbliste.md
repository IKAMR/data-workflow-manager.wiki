# Source, Work og jobbliste

DWM skiller tydelig mellom **arkivuttrekket som kontrolleres**, **arbeidsområdet der kontrollresultatene opprettes** og **jobblisten som samler flere jobber**.

## Tre ulike steder

| Rolle | Fiktivt eksempel | Betydning |
|---|---|---|
| **Source** | `D:\Testarkiv\1599\Source\1599_001_TestSak_Sakarkiv` | Arkivuttrekket, leses av DWM |
| **Work** | `F:\DWM-Work\1599\1599_001` | Analyser, kontrollpunkter, logger, evidens og rapporter |
| **Jobbliste** | `C:\Testarkiv\1599\Jobblister\1599_Testkommune_3jobber.n5jobs` | Felles liste med JOB-001, JOB-002, JOB-003 |

**Alle stiene er eksempler**. De trenger ikke finnes på din PC. Bytt stasjonsbokstaver og mapper etter reelt testmiljø.

### Forslått teststruktur

```text
D:\Testarkiv\1599\Source\
    1599_001_TestSak_Sakarkiv\
    1599_002_TestSak_Byggesak\
    1599_003_TestSak_Planarkiv\

F:\DWM-Work\1599\
    1599_001\
    1599_002\
    1599_003\

C:\Testarkiv\1599\Jobblister\
    1599_Testkommune_3jobber.n5jobs
```

**Ikke opprett eller endre Source fra DWM for å få kontrollen til å gå.** Source kan være skrivebeskyttet og skal ikke fungere som midlertidig resultatlagring.

## Jobb-ID og uttrekksnavn

- `JOB-001` er jobbens ID i den åpne jobblisten.
- `1599_001_TestSak_Sakarkiv` er det fiktive uttrekksnavnet.
- Flere jobber i én `.n5jobs` må ikke ha samme autoritative Work-område ved en feil.
- Work kan inneholde en varig identitet og historikk, mens `.n5jobs` også fungerer som en oversikt/indeks. Flytt ikke mapper manuelt mellom disker uten kontrollert omkobling.

## Førkontroll

DWM skal kontrollere tilgjengelig Source, arbeidsmappe, lagringsroller og avhengigheter før kjøring. Hvis DWM ber om å opprette eller ta i bruk Work, les forslaget og godkjenn bare når stien tilhører riktig uttrekk.

**Neste:** [[Én jobb i Enkel modus|05-En-jobb-i-Enkel-modus]].
