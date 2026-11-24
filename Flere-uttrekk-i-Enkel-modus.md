# Flere uttrekk i Enkel modus

Du kan legge **flere arkivuttrekk i én kontroll** og kjøre dem etter tur fra **Enkel modus**. Hvert uttrekk blir en egen jobb med **egen Source, egen Work-mappe og egen kjørestatus**. Jobbene samles i én lagret DWM-jobbliste (`.n5jobs`).

Denne veiledningen følger en faktisk gjennomført kontroll med tre Noark 5-uttrekk:

| Jobb | Uttrekk |
| --- | --- |
| **JOB-001** | 1525_004 WebSak Aaknes1-3 (2008–2022) |
| **JOB-002** | 1525_005 WebSak STFJ (2009–2015) |
| **JOB-003** | 1525_006 WebSak STHA1-4 (2004–2023) |

Stier, jobblistenavn og antall deljobber i bildene er eksempler fra dette oppsettet, ikke påkrevde standardverdier.

Er dette første gang du bruker DWM? Følg først [Enkel brukerveiledning – ett uttrekk](Enkel-brukerveiledning) for valg av `info.xml`, Source, Work og kontroller. Her beskrives **det som er annerledes når du har flere jobber**.

## 1. Registrer første uttrekk og lagre kontrollen

Velg det første uttrekket, velg en tom Work-mappe for dette uttrekket og kontroller hvilke analyser som skal kjøres. Gå til **3. Kontroller / kjør**.

Trykk **Lagre** og velg navn og plassering for én felles `.n5jobs`-fil. Når filen er lagret, viser DWM en melding om at jobblisten **oppdateres automatisk**. Dette er kontrollfilen for hele jobblisten, ikke en kopi av arkivuttrekket.

![Første jobb lagret og knappen Legg til nytt uttrekk](images/enkel-multi/01-lagre-og-legg-til.png)

**Bruk «Legg til nytt uttrekk» for å utvide denne kontrollen.** Knappen **Ny kontroll** er noe annet: Den starter et nytt, tomt kontrolloppsett. Lagrede jobblister og resultater blir ikke slettet av den grunn, men du forlater den gjeldende kontrollen.

## 2. Legg til de to neste uttrekkene

1. Klikk **Legg til nytt uttrekk**. DWM viser et nytt, ikke registrert uttrekk mens den eksisterende jobben beholdes.
2. Velg neste **Source** med **Finn uttrekk...** eller les `info.xml`. Kontroller alltid at foreslått mappe er riktig.
3. Velg en **egen, tom Work-mappe** for dette uttrekket. DWM registrerer deretter jobben i den samme jobblisten.
4. Gjenta for uttrekk nummer tre.

I eksemplet ble **1525_005** registrert som `JOB-002` og **1525_006** som `JOB-003`. Skjermen viser da **«3 uttrekk registrert»**. I nedtrekkslisten **Bytt uttrekk** kan du velge hvilken jobb du vil se på. *Aktivt uttrekk* er bare jobben som vises – det betyr ikke at de andre er borte.

![Tre uttrekk registrert, siste jobb med egen Work-mappe](images/enkel-multi/02-tre-uttrekk-egen-work.png)

**Source og Work må være atskilt**, og hver jobb skal ha sin egen Work-mappe. Mappene kan følge samme struktur, men skal ikke peke til nøyaktig samme resultatområde.

## 3. Kontroller oppsettet før samlet kjøring

Velg **3. Kontroller / kjør**. Bruk **Bytt uttrekk** for å kontrollere den enkelte jobben, og se gjerne på **Kjøredetaljer...** før start. I eksemplet hadde hver jobb **17 deljobber** og alle var **Ikke startet**.

De fire hovedkontrollene som var krysset av i eksemplet, var DWM, direkte Siegfried-identifikasjon og begge Arkade 5 CLI-kontrollene. Dette var **operatørens oppsett**, ikke et krav for flerjobbkjøring. Hvis du velger Siegfried eller Arkade 5 CLI, må verktøyene være tilgjengelige og testet i [Setup → Eksterne verktøy](Setup#eksterne-verkt%C3%B8y). Du kan kjøre flere jobber med bare DWMs egne kontroller.

Nederst i kjørepanelet finner du både **Start kontroll** (den valgte jobben) og **Kjør alle klare (3)** (alle de tre klare jobbene i listen). Velg **Kjør alle klare (3)** når målet er én samlet kjøring.

![Samlet kjøring: Kjør alle klare (3)](images/enkel-multi/03-kjor-alle-klare.png)

**«Fortsett og kjør resterende»** brukes særlig når en jobbliste også inneholder avbrutte eller delvis kjørte jobber. Når alle tre er nye og klare, er **Kjør alle klare** det enkleste valget.

## 4. Bekreft rekkefølgen og start

DWM viser en bekreftelse med jobbene i kjørerekkefølge før start. I dette eksemplet:

1. `JOB-001` – 1525_004 WebSak Aaknes1-3
2. `JOB-002` – 1525_005 WebSak STFJ
3. `JOB-003` – 1525_006 WebSak STHA1-4

![Bekreft kjørerekkefølgen for tre jobber](images/enkel-multi/04-bekreft-jobbrekkefolge.png)

Kontroller at alle tre er riktige, og velg **Yes/Ja**. Jobbene kjøres **sekvensielt**, én etter én. DWM gjennomfører forkontroll før oppstart og stopper den samlede kjøringen ved første tekniske feil. Det er derfor viktig å følge med på eventuell feilstatus før du starter resterende jobber senere.

## 5. Følg med mens DWM kjører

Under kjøringen vises en egen **Kjørestatus** øverst i Enkel modus. Den viser **hvilken jobb** som kjører, fremdriften i denne jobben, aktiv deljobb og siste aktivitetsmelding.

![JOB-001 kjører mens tre uttrekk er registrert](images/enkel-multi/05-kjorestatus-batch.png)

I skjermbildet er `JOB-001` i gang og viser **18 % (3 av 17 deljobber fullført)**. Den aktive deljobben har **egen fremdriftsprosent**. Det er to forskjellige prosentverdier: Den første gjelder jobbens deljobber, den andre gjelder arbeidet *innen én deljobb*.

Samtidig viser knappen **Kjør alle klare (2)** at to jobber fortsatt står klare. **Du skal ikke trykke på den på nytt mens den samlede kjøringen pågår.** Batch-kjøringen går videre til neste jobb når den forrige er ferdig, så lenge den ikke blir stoppet av en feil eller et avbrudd.

Du kan åpne **Kjøredetaljer...** for å se deljobbene i jobben som behandles. Logg og resultater finnes også for hver jobb.

## 6. Kontroller at alle tre jobbene er fullført

Når den samlede kjøringen er ferdig, velger du **JOB-001**, **JOB-002** og **JOB-003** etter tur i **Bytt uttrekk** og kontrollerer statusen for hver av dem.

I eksempelkjøringen ble resultatet:

| Jobb | Status | Deljobber |
| --- | --- | --- |
| JOB-001 | **Ferdig – 100 %** | **17/17 fullført** |
| JOB-002 | **Ferdig – 100 %** | **17/17 fullført** |
| JOB-003 | **Ferdig – 100 %** | **17/17 fullført** |

![Siste jobb fullført, ingen klare eller gjenstående jobber](images/enkel-multi/06-fullfort-siste-jobb.png)

I eksemplet viser begge batch-knappene **(0)**: Det finnes ingen flere klare eller gjenstående jobber å starte i denne jobblisten. Velg **Kjøredetaljer...** for å kontrollere `17/17`, og bruk **Se resultatvisninger...** for å lese rapporter og funn fra hver jobb.

**Viktig:** *Ferdig* og *100 %* beskriver at den tekniske arbeidsflyten ble fullført. Det betyr **ikke** at uttrekket er faglig godkjent. Hver jobb må vurderes ut fra sine egne funn, rapporter og evidens.

## 7. Se hele jobblisten i Avansert modus (valgfritt)

Du trenger ikke Avansert modus for å gjennomføre denne flerjobbkjøringen. Men du kan bytte modus for å få en **samlet jobbliste** med status og prosent for alle tre jobbene samtidig.

![De samme tre jobbene er ferdige i Avansert modus](images/enkel-multi/07-tre-jobber-avansert.png)

Her er alle tre jobbene synlige i jobbpanelet med **Ferdig / 100 %**. Velger du én jobb, viser DWM den jobbens Source, Work, arbeidsflyt, detaljer og logg. **Det er den samme lagrede `.n5jobs`-filen**, ikke en ny kopi av jobbene.

## Hvis du skal fortsette eller utvide kontrollen

- **Legge til flere uttrekk:** Åpne den lagrede kontrollen, bruk **Legg til nytt uttrekk** og velg egen Source og Work for den nye jobben.
- **Fortsette etter avbrudd eller feil:** Kontroller hvilken jobb som stoppet og bruk passende **Fortsett**-handling. **Fortsett og kjør resterende** er laget for å kombinere videreføring av delvis kjørte jobber med jobber som ennå ikke har startet. Avsluttede jobber skal ikke kjøres på nytt bare fordi andre gjenstår.
- **Åpne resultatene senere:** Åpne `.n5jobs`-filen og velg ønsket jobb. Resultater og logg ligger i den jobbens Work-område.

For detaljer om én enkelt jobb: [Enkel brukerveiledning](Enkel-brukerveiledning). For mer kontroll over arbeidsflyt og status: [Avansert brukerveiledning](Avansert-brukerveiledning).

---

[Enkel brukerveiledning](Enkel-brukerveiledning) · [Setup](Setup) · [Til forsiden](Home)
