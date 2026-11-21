# Tre uttrekk i samme jobbliste – Enkel modus

Denne gjennomgangen viser hvordan tre uavhengige Noark 5-uttrekk kan registreres i **én felles `.n5jobs`**, kontrolleres sekvensielt og inspiseres hver for seg.

## Fiktiv jobbliste

| Valg i «Bytt uttrekk» | Source | Work |
|---|---|---|
| JOB-001 – `1599_001_TestSak_Sakarkiv` | `D:\Testarkiv\1599\Source\1599_001_TestSak_Sakarkiv` | `F:\DWM-Work\1599\1599_001` |
| JOB-002 – `1599_002_TestSak_Byggesak` | `D:\Testarkiv\1599\Source\1599_002_TestSak_Byggesak` | `F:\DWM-Work\1599\1599_002` |
| JOB-003 – `1599_003_TestSak_Planarkiv` | `D:\Testarkiv\1599\Source\1599_003_TestSak_Planarkiv` | `F:\DWM-Work\1599\1599_003` |

## 1. Registrer JOB-001

Følg [[Én jobb i Enkel modus|05-En-jobb-i-Enkel-modus]], men **ikke start kjøringen ennå**. Kontroller at den første jobben er registrert, lagret og står som **Klar**.

## 2. Legg til JOB-002

1. Klikk **Legg til nytt uttrekk** – dette oppretter et nytt uttrekksutkast, ikke en ny jobbliste.
2. Velg Source og en **egen** Work-mappe for `1599_002_TestSak_Byggesak`.
3. Velg passende kontroller og registrer/lagre jobben.
4. Kontroller at jobblisten nå har **2 uttrekk registrert**.
5. Bytt mellom JOB-001 og JOB-002. Kontroller at Source, Work og navn ikke byttes om.

## 3. Legg til JOB-003

1. Klikk **Legg til nytt uttrekk** igjen.
2. Velg Source og egen Work for `1599_003_TestSak_Planarkiv`.
3. Registrer og lagre.
4. Nå skal feltet **Bytt uttrekk** vise tre jobber: JOB-001, JOB-002 og JOB-003.
5. Bekreft at felles jobblistefil fortsatt er den samme `.n5jobs`.

## 4. Kontroller før start

- [ ] **3 uttrekk registrert**.
- [ ] Alle tre jobber har status **Klar**.
- [ ] Hver jobb har **sin egen Source og Work**.
- [ ] Alle ønskede kontrollbokser er riktige for hver jobb.
- [ ] `.n5jobs` er lagret.
- [ ] Kjøredetaljer viser forventede deljobber for valgt profil.

## 5. Kjør alle klare

1. Åpne trinn **3. Kontroller / kjør** i Enkel modus.
2. Klikk **Kjør alle klare (3)**.
3. Kontroller at bekreftelsen lister jobber i ønsket rekkefølge: **JOB-001 → JOB-002 → JOB-003**.
4. Les meldingen: kjøringen er **sekvensiell** og stopper ved første tekniske feil.
5. Bekreft start.
6. Under kjøringen skal aktiv jobb oppdateres i **Kjørestatus** øverst og i **Kjøredetaljer**, også når programmet går over til JOB-002 og JOB-003.

Hvis en jobb feiler, skal de resterende ikke feilaktig markeres som fullført. Bruk [[Fortsett og nullstill|09-Fortsett-nullstill-og-kjor-pa-nytt]] når feilen er forstått.

## 6. Etter kjøring

Velg JOB-001, JOB-002 og JOB-003 i **Bytt uttrekk**. Hver jobb skal vise sin egen status, fremdrift, resultater, kjørelogg og Work-plassering. Når alle er ferdige, skal knappen for klare jobber vise **Kjør alle klare (0)**.

**Ikke bruk «Kjør kontroll på nytt» bare for å se resultatene.** Bruk **Se resultatvisninger…**, **Kjøredetaljer…** eller **Kvalitetssikring / rapport…** i stedet.
