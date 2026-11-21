# Første kontroll: én jobb i Enkel modus

Eksempel: **1599 Test kommune**, uttrekk `1599_001_TestSak_Sakarkiv` (2020–2025). Vi tar utgangspunkt i at et egnet testuttrekk allerede finnes og at Setup er lagret.

## Trinn 1 – Velg uttrekk

1. Åpne DWM og gå til **Kontroll → Enkel modus**.
2. Klikk **Ny kontroll** hvis du skal starte en helt ny jobbliste. Vær oppmerksom på at dette lukker gjeldende kontroll i brukergrensesnittet; lagre først hvis DWM ber om det.
3. Klikk **1. Velg uttrekk**.
4. Velg Source-roten `D:\Testarkiv\1599\Source\1599_001_TestSak_Sakarkiv`.
5. Kontroller at det faktisk er riktig uttrekk og at relevante metadatafiler, for eksempel `arkivstruktur.xml`, finnes der de skal.

## Trinn 2 – Arbeidsmappe

1. Klikk **2. Arbeidsmappe**.
2. Velg et eget Work-område, eksempelvis `F:\DWM-Work\1599\1599_001`.
3. Les DWM-kontrollen av Work. Eksisterende Work kan inneholde annen jobbstatus; bekreft aldri bare fordi mappen eksisterer.
4. Godkjenn foreslått mappeopprettelse når plasseringen er riktig.

## Trinn 3 – Kontroller / kjør

1. Klikk **3. Kontroller / kjør**.
2. Velg de ønskede kontrollene:
   - **DWM – Noark 5-test og depotrapport**
   - **Siegfried – PRONOM filidentifikasjon**
   - **Arkade 5 CLI – Noark 5-test**
   - **Arkade 5 CLI – PRONOM-analyse**
3. Velg eventuelt automatisk åpning av **Resultatvisninger**, **Kjøredetaljer** og **Kjørelogg**.
4. Kontroller kjøreprofil og eventuelle tilleggsoperasjoner før du starter.
5. Klikk **Lagre** for jobblisten. Første gang må du velge et `.n5jobs`-filnavn, for eksempel `1599_Testkommune_3jobber.n5jobs`.
6. Klikk **Start kontroll**. DWM kan be om førkontroll, godkjenning av Work og bekreftelse.

## Hva du bør se

- Én registrert jobb, eksempelvis **JOB-001**.
- Status **Kjører** mens kontroller utføres.
- Samlet fremdrift og aktiv deljobb i den øverste kjørestatusen.
- **Kjøredetaljer** med nummerert deljobbliste og hendelsesinformasjon.
- Etter endt arbeidsflyt: enten **Ferdig**, **Feil**, **Venter ved kontrollpunkt** eller annen relevant sluttstatus.

**Ikke likestill 100 % med bestått kontroll.** Gå videre til resultatvisning og faglig vurdering.

## Hvis du vil legge til flere uttrekk

Du skal **ikke** bruke Ny kontroll for å legge et andre uttrekk i samme jobbliste. Bruk **Legg til nytt uttrekk**. Se [[Tre jobber i Enkel modus|06-Tre-jobber-i-Enkel-modus]].
