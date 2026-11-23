# Enkel brukerveiledning

**Enkel modus** leder deg fra et Noark 5-uttrekk til en kontroll med rapporter og resultater. Du kan bruke DWM alene, eller legge til uavhengige kontroller med **Siegfried** og **Arkade 5 CLI**.

Denne gjennomgangen følger ett konkret eksempel: **1525_004 WebSak Aaknes1-3 (2008–2022)**. Mappene, filnavnene og kontrollvalgene er eksempler fra en faktisk kjøring – de er ikke obligatoriske standardverdier på andre maskiner.

## 1. Åpne Enkel modus

Start DWM med `start.bat` og velg **Kontroll – Enkel modus**. Du får fire trinn: **1. Velg uttrekk**, **2. Arbeidsmappe**, **3. Kontroller / kjør** og **Oversikt**. Bruk **Neste →** eller klikk direkte på trinnene.

![Enkel modus – velg arkivuttrekk](images/enkel/enkel-velg-uttrekk.png)

## 2. Velg uttrekk og eventuelt info.xml

Du kan begynne på to måter:

- **Finn uttrekk...:** Velg mappen som faktisk inneholder Noark 5-uttrekket (Source).
- **Info.xml – Les / endre:** Velg eller dra inn uttrekkets `info.xml`. DWM kan forsøke å finne en tilhørende uttrekksmappe i nærheten av XML-filen.

I eksemplet ligger `info.xml` i pakkens rotmappe, mens selve Noark 5-uttrekket ligger lenger nede:

```text
1525_004_E-1525-2025-0001/
  1525_004_..._info.xml
  content/
    sip/
      content/                  <- Source (Noark 5-uttrekket)
  repository_operations/
    dwm4/
      a08/                     <- Work (valgt i neste trinn)
```

Etter innlesing av `info.xml` kan DWM vise meldingen **«Uttrekk funnet ved info.xml»** og foreslå `...\content\sip\content` som Source. Meldingen advarer samtidig om at det **ikke er bekreftet at metadataene beskriver samme uttrekk**. Kontroller at foreslått mappe hører til riktig uttrekk før du svarer **Yes/Ja**. Svar **No/Nei** dersom koblingen er feil, og velg riktig uttrekksmappe manuelt.

Fyll gjerne ut **LABEL**, for eksempel `1525_004 WebSak Aaknes1-3 (2008-2022)`. Det gjør jobben lettere å kjenne igjen. Original `info.xml` bevares; eventuelle endringer i DWM lagres separat i Work.

**Når trinnet er riktig:** Source-feltet viser uttrekksmappen og DWM melder **«Noark 5-uttrekksmappe gjenkjent.»**

## 3. Velg arbeidsmappe (Work)

Åpne **2. Arbeidsmappe** og klikk **Velg Work...**. Her lagres kontrollresultater, evidens, rapporter og jobbdata – adskilt fra selve uttrekksmappen.

I eksemplet ble følgende tomme mappe valgt:

```text
I:\arkiv-noark5\1525\1525_004_E-1525-2025-0001\repository_operations\dwm4\a08
```

Dette er **en operatørvalgt mappe**, ikke en mappe som alle må bruke. DWM bruker mappen du velger; den legger ikke automatisk på `dwm4\a08`.

**Viktig:** Velg Work utenfor selve Source-mappen. For en ny kontroll er en egen, tom Work-mappe det tryggeste. Hvis en mappe allerede inneholder jobbdata, må du kontrollere hvilken jobb de tilhører – ikke bruke en annen jobbs Work ukritisk.

**Når trinnet er riktig:** DWM viser **«Work valgt: ... (tom mappe)»** eller en annen status som forklarer innholdet i valgt Work.

## 4. Velg kontroller – med eller uten eksterne verktøy

Åpne **3. Kontroller / kjør**. I gjennomgangens skjermbilde er alle fire hovedkontroller avkrysset. Det skyldes tidligere valgte innstillinger på denne maskinen. **At en kontroll er avkrysset, betyr ikke at tilhørende program er installert eller testet.**

| Kontroll i Enkel modus | Hva den gjør | Hva må være tilgjengelig? |
| --- | --- | --- |
| **DWM – Noark 5-test og depotrapport** | DWMs egne Noark 5-kontroller og rapportering | DWM; verken Arkade 5 CLI eller Siegfried kreves for denne kontrollen |
| **Siegfried – PRONOM filidentifikasjon** | Selvstendig filformatidentifikasjon og evidens i DWM | Siegfried (`sf.exe`) |
| **Arkade 5 CLI – Noark 5-test** | Kjører Arkade 5s Noark 5-kontroll | Arkade 5 **CLI** |
| **Arkade 5 CLI – PRONOM-analyse** | Kjører Arkade 5s PRONOM-kontroll | Arkade 5 **CLI** |

### Hvilke valg bør du bruke?

| Situasjon | Kryss av |
| --- | --- |
| **Ingen Arkade 5 CLI eller Siegfried installert** | Bare **DWM – Noark 5-test og depotrapport** |
| **Siegfried installert, men ikke Arkade 5 CLI** | **DWM** og **Siegfried – PRONOM filidentifikasjon** |
| **Arkade 5 CLI installert, men ikke separat Siegfried for DWM** | **DWM** og ønsket(e) **Arkade 5 CLI**-kontroll(er); fjern krysset for DWMs Siegfried-kall |
| **Begge verktøy installert og kontrollert** | Alle fire, slik som i eksemplet, hvis du ønsker de ulike kontrollresultatene |

De to **Arkade 5 CLI**-avkryssingene er separate: Du kan velge bare Noark 5-testen, bare PRONOM-analysen eller begge. **Arkade 5s PRONOM-kontroll og DWMs direkte Siegfried-kontroll er forskjellige kjøringer.** Du kan bruke begge for å få separate resultatgrunnlag, men det gir også mer arbeid og lengre kjøretid.

### Kontroller eksterne verktøy før kjøring

Hvis du har krysset av for Arkade 5 CLI, må du ha installert **CLI-utgaven** og kontrollert `Arkivverket.Arkade.CLI.exe` i **Setup → Eksterne verktøy → Test CLI / versjon**. Vanlig Arkade 5-skrivebordsutgave erstatter ikke CLI-programfilen.

Hvis du har krysset av for **Siegfried – PRONOM filidentifikasjon**, må DWM finne en fungerende `sf.exe`. Vi anbefaler installasjon og oppdatering gjennom SIARD Workflow Manager, og kontroll med **Setup → Eksterne verktøy → Test / versjon**.

Se [Setup – Eksterne verktøy](Setup#eksterne-verkt%C3%B8y) for nedlastingslenker og trinnvis oppsett. Du trenger **ikke** installere begge programmene dersom du bare skal bruke DWMs egne kontroller.

**Hvis kontrollen ikke kan starte på grunn av et manglende verktøy:** Installer og test verktøyet, eller fjern avkryssingen for den aktuelle kontrollen og opprett/kjør kontrollen med de gjenværende valgene. Kontroller at den registrerte jobbens arbeidsflyt samsvarer med valgene før du starter på nytt.

### Andre valg på samme skjerm

- **Kjøreprofil...**, **Endre rekkefølge på deljobber...** og **Legg til a7-etterbehandling...** er tilpasninger du normalt kan la stå urørt ved første kontroll.
- **Åpne Resultatvisninger etter kjøring**, **Åpne Kjøredetaljer ved start** og **Åpne kjørelogg ved start** styrer hvilke vinduer som åpnes automatisk. De endrer ikke hvilke analyser som utføres.

## 5. Lagre kontrollen før du starter

Når Source og Work er valgt, kan skjermen vise:

> **Aktivt uttrekk: JOB-001** · **Status: Registrert, ikke kjørt** · **Lagring: Ikke lagret til fil**

Det betyr at jobben er opprettet i DWM, **men ennå ikke lagret som en jobbliste på disk**. Dette er to forskjellige ting. Vi anbefaler derfor å lagre før en større kjøring.

Klikk **Lagre** eller **Lagre som...**, og lagre en `.n5jobs`-fil. I eksemplet ble den lagret under en egen `jobblister`-undermappe i Work med et beskrivende navn:

```text
...\repository_operations\dwm4\a08\jobblister\1525_004_WebSak_Aaknes1-3_2008-2022.n5jobs
```

Plasseringen og navnet er valgfrie. **`.n5jobs` lagrer kontrolloppsettet og jobblisten; det er ikke selve arkivuttrekket.** Senere kan du åpne filen med **Åpne...** for å fortsette arbeidet.

## 6. Start kontrollen og følg resultatene

Kontroller at riktig jobb, Source, Work og ønskede avkryssinger vises. Klikk **Start kontroll**.

- **Kjøredetaljer...** viser status for deljobbene.
- **Se resultatvisninger...** åpner de tilgjengelige analysene og rapportene.
- **Stopp kjøring** brukes dersom du må avbryte. Kontroller status og tilgjengelige fortsettelsesvalg før du eventuelt starter igjen.
- **Oversikt** samler opplysninger om kontrollen.

I skjermbildet står **JOB-001 – Klar – 0 % fullført**, så selve kjøringen er **ennå ikke startet**. Knappene **Kjør alle klare** og **Fortsett og kjør resterende** brukes ved kjøring og gjenopptakelse av jobblister; for én ny jobb er **Start kontroll** det tydeligste valget.

**Fullført kontroll betyr ikke at arkivuttrekket er faglig godkjent.** Resultatene må vurderes.

## Flere uttrekk i Enkel modus

**Legg til nytt uttrekk** legger en ny jobb til den eksisterende kontrollen/jobblisten. **Ny kontroll** starter et nytt, tomt oppsett. De er altså ikke samme handling. Du kan også bytte til **Avansert modus** for flere detaljer og mer omfattende arbeidsflyter.

Se [Avansert brukerveiledning](Avansert-brukerveiledning) for flerjobblister, deljobber og gjenopptakelse.

---

[Setup](Setup) · [Installering](Installering) · [Til forsiden](Home)
