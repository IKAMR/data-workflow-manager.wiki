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

## 6. Kjøreinformasjon – før, under og etter kontrollen

Denne delen følger **JOB-001: 1525_004 WebSak Aaknes1-3 (2008–2022)** gjennom én komplett kjøring. Alle fire hovedkontroller var valgt i eksemplet, og DWM viste **17 deljobber**. Antallet avhenger av valgt arbeidsflyt og kontrolloppsett; fire avkryssinger betyr altså ikke fire deljobber.

### Før start: kontroller at jobben er lagret og klar

Etter at kontrollen er lagret som `.n5jobs`, vises **«Lagret i ... (oppdateres automatisk)»** under *Uttrekk klart for kontroll*. Dette skiller seg fra den tidligere meldingen **«Registrert, ikke kjørt»**: Jobben er registrert, og jobblisten er nå også lagret på disk, men ingen kontroll er utført.

Før første start viser eksemplet:

| Visning | Status |
| --- | --- |
| Aktivt uttrekk | `JOB-001` |
| Jobbstatus | `Klar` / `Registrert, ikke kjørt` |
| Fremdrift | **0 %** |
| **Kjøredetaljer** | **0/17 operasjoner**; alle har status **Ikke startet** |

Trykk **Kjøredetaljer...** for å se hvilke deljobber kontrollen består av *før* du starter. Kontroller at riktig uttrekk og riktig lagret kontroll er valgt. Trykk deretter **Start kontroll**.

### Under kjøring: to ulike fremdriftsmål

Når jobben starter, får Enkel modus en egen **Kjørestatus** øverst. Her vises både fremdrift for **hele jobben** og status for **aktiv deljobb**.

I eksemplet viser DWM på et tidspunkt:

- **JOB-001 – Kjører – 18 % fullført:** Tre av 17 deljobber er fullført.
- **Aktiv deljobb 4 av 17: Noark 5 XPath-tester 2026.**
- **43 %** på linjen for aktiv deljobb: Fremdrift *innen denne deljobben*, ikke 43 % av hele kontrollen.
- **Siste melding** viser hvilken test som behandles. **Tid siden faktisk kjøremelding** er tiden siden siste oppdatering, ikke hvor lenge hele kontrollen har kjørt. På en senere deljobb viser Kjøredetaljer eksempelvis **Test 26/60 – C24 / N5.26 – Dokumentobjekt**.

**De to prosentene må ikke forveksles.** Jobbprosenten viser hvor mange deljobber som er fullført, og er ikke et sikkert anslag for gjenstående tid. Noen deljobber kan ta vesentlig lengre tid enn andre.

### Følg deljobbene i Kjøredetaljer

Åpne **Kjøredetaljer...**. Vinduet har en tabell med **Nr.**, **Deljobb** og **Status**. Under kjøring går deljobbene fra **Ikke startet** til **Kjører** og deretter **Fullført** når de lykkes.

I denne arbeidsflyten kan de 17 deljobbene grovt deles inn slik:

| Nr. i eksemplet | Hva som kjøres |
| --- | --- |
| **1–3** | Metadataoversikt, XML-validering og analyse av arkivstruktur |
| **4–8** | DWM Noark 5- og XPath-kontroller, samt direkte Siegfried-identifikasjon |
| **9–10** | Arkade 5 CLI: Noark 5-test og PRONOM-analyse |
| **11–14** | Import og sammenstilling av evidens, blant annet **A210**, **A220** og **A230** |
| **15–17** | Samlede Noark 5-visninger, depotvalideringsrapport og utkast til KS-grunnlag (**A260**) |

Dette er **eksempelkjøringen**, ikke en fast liste for alle arbeidsflyter. Fjerner du eksempelvis Arkade 5 CLI-kontrollene, endres arbeidsflyten og deljobboversikten.

Lenger ned i **Kjøredetaljer** finnes informasjon om gjennomførte operasjoner:

| Felt/område | Slik leses det |
| --- | --- |
| **Tid** | Tidspunkt for registrert kjøring |
| **Deljobb** | Hvilken operasjon posten gjelder |
| **Kjøring** | Type gjennomføring, for eksempel *Arbeidsflyt* |
| **Teknisk** | Teknisk gjennomføringsstatus, for eksempel *Gjennomført* |
| **Resultatfiler** | Antall registrerte resultatfiler for den operasjonen; **0** betyr ikke alene at operasjonen feilet |
| **Lagret jobbstatus (ikke hendelseslogg)** | Oppsummerer lagret status for hver deljobb, ikke alle hendelsene under kjøring |
| **Faktiske, lagrede kjøringer** | Viser registrerte kjøringer, for eksempel *Hele arbeidsflyten – OK* |

Bruk **Logg** nederst i Kjøredetaljer dersom du vil undersøke hendelser og meldinger mer detaljert. Loggen og den lagrede jobbstatusen har forskjellige formål.

### Etter kjøring: 17/17 og 100 %

I det ferdige eksemplet viser Enkel modus:

- **Status: Kontroll fullført** og **JOB-001 – Ferdig – 100 % fullført**.
- **Kjøredetaljer: Ferdig – 17/17 operasjoner**.
- Samtlige 17 deljobber står som **Fullført**, og oppsummeringen viser **OK (lagret)**.
- **Kjør alle klare (0)** og **Fortsett og kjør resterende (0)** betyr at det ikke står flere klare eller gjenstående jobber i denne jobblisten.
- Knappen **Kjør kontroll på nytt** blir tilgjengelig dersom du vil gjenta kontrollen. **Kvalitetssikring / rapport...** er et eget neste steg.

En jobb kan altså være **teknisk fullført** uten at arkivuttrekket er **faglig godkjent**. Rapportene, funnene og evidensen må vurderes etter kjøringen. DWM sier også uttrykkelig **«Fullført kontroll betyr ikke faglig godkjent uttrekk»**.

**Resultatvisninger og faglig gjennomgang kommer i neste del av veiledningen.** Denne seksjonen beskriver bare hvordan du ser at arbeidsflyten har startet, hvor langt den har kommet, og om alle deljobbene ble kjørt ferdig.

## Flere uttrekk i Enkel modus

**Legg til nytt uttrekk** legger en ny jobb til den eksisterende kontrollen/jobblisten. **Ny kontroll** starter et nytt, tomt oppsett. De er altså ikke samme handling. Du kan også bytte til **Avansert modus** for flere detaljer og mer omfattende arbeidsflyter.

Se [Avansert brukerveiledning](Avansert-brukerveiledning) for flerjobblister, deljobber og gjenopptakelse.

---

[Setup](Setup) · [Installering](Installering) · [Til forsiden](Home)
