# 3. Tre uttrekk i samme jobbliste - med bilde

**Mål:** Registrer JOB-001, JOB-002 og JOB-003 i samme `.n5jobs`, og kjør dem samlet når alle tre er klare. Dette er **tre selvstendige jobber**, ikke tre kopier av en jobb.

![Bytt uttrekk, Legg til nytt uttrekk og Lagre](./images/02-jobbliste.png)

[Se bilde 2 i full størrelse](./images/02-jobbliste.png)

## 1 - Bytt uttrekk

Bruk **Bytt uttrekk** for å se eller endre hvilken av de registrerte jobbene som vises i Enkel modus. Det som vises i feltene for Source, Work, kjøreprofil og status skal tilhøre den **valgte JOB-ID-en**.

## 2 - Legg til nytt uttrekk

Etter å ha registrert JOB-001, klikk **Legg til nytt uttrekk**. Registrer:

| Jobb | Fiktivt uttrekk | Egen Work |
|---|---|---|
| JOB-001 | `1599_001_TestSak_Sakarkiv` | `F:\DWM-Work\1599\1599_001` |
| JOB-002 | `1599_002_TestSak_Byggesak` | `F:\DWM-Work\1599\1599_002` |
| JOB-003 | `1599_003_TestSak_Planarkiv` | `F:\DWM-Work\1599\1599_003` |

**Ikke bruk Ny kontroll** når du bare skal legge til neste uttrekk i samme jobbliste. Gjenta **Legg til nytt uttrekk** for JOB-003. Sjekk at teksten blir **3 uttrekk registrert**.

## 3 - Lagre jobblisten

Klikk **Lagre** ved behov, eller bruk lagringsvalget i oppsettet. Den samme `.n5jobs`-filen skal peke til alle tre jobbene. Automatisk lagring av jobbstatus er en funksjon som må kunne kontrolleres i den aktuelle programversjonen.

## 4 - Start alle klare

Når de tre jobbene står som **Klar**, skal knappen nederst vise **Kjør alle klare (3)**. Les bekreftelsesdialogen som viser JOB-001, JOB-002 og JOB-003 og start dersom dette er riktig rekkefølge.

- Kjøring er **sekvensiell**: DWM gjennomfører en jobb og går deretter videre til neste, så lenge ingen stoppende teknisk feil oppstår.
- Kjørestatus og Kjøredetaljer skal følge den **faktisk kjørende** jobben.
- Etter at alle tre er fullført, kan knappen vise **Kjør alle klare (0)**. Det er normalt.

> Bildet i denne leksjonen er tatt **etter** at jobbene var fullført, derfor vises 3 registrerte og 0 klare jobber, ikke startsituasjonen med 3 klare jobber.

## 5 - Kontroll etter fullføring

Velg JOB-001, JOB-002 og JOB-003 etter tur og sjekk at hver jobb har sin egen **status**, **Work**, **kjørehistorikk**, **resultatvisning** og **KS-utkast**.

**Neste:** [[4. Resultater og KS|B04-Resultater-med-bilder]]. Se også [[detaljert trejobbsveiledning|06-Tre-jobber-i-Enkel-modus]].
