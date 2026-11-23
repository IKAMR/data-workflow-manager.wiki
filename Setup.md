# Setup

**Setup** er stedet for innstillinger som gjelder DWM generelt. Du trenger vanligvis **ikke** endre noe her for å starte din første kontroll.

## Åpne Setup

Klikk **Setup...** øverst i hovedvinduet.

![Knappen Setup i hovedvinduet](images/setup/apne-setup.png)

Velg ønsket fane, gjør endringene og klikk **Lagre** nederst til høyre. **Avbryt** beholder de tidligere innstillingene.

## Hva finner du i fanene?

| Fane | Når bruker du den? |
| --- | --- |
| **Oppstart og profil** | Når du vil velge startside, Enkel/Avansert modus eller arbeidsprofil. |
| **Generelt** | Når du vil bestemme standardmapper for midlertidige filer, logger, Setup eller jobblister. |
| **Arbeidsflyt** | Når du vil velge hvilke kontroller nye Noark 5-jobber skal bruke. |
| **Mapper og Work** | Når du vil velge en fast mappestruktur for nye jobber. |
| **Eksterne verktøy** | Når du vil finne og kontrollere Arkade 5 eller Siegfried. |
| **Utseende og vinduer** | Når du vil endre farger, tema eller plassering av vinduer. |
| **Filformatvurdering** | Når du vil velge faglig vurderingsgrunnlag for filformater. |

### Oppstart og profil

Du kan velge **Alltid Enkel modus**, **Alltid Avansert modus** eller sist brukte modus. Du kan også velge om programmet starter på **Startside** eller **Kontroll**. Valgene påvirker neste oppstart, ikke eksisterende jobber.

### Generelt

Feltene for Temp-mappe, kjørelogger, Setup og jobblister er valgfrie. **Tomme felt er helt i orden** – DWM bruker da standardplasseringer. Du trenger ikke opprette disse mappene på forhånd.

### Arbeidsflyt

Her velger du **standard kjøreprofil for nye Noark 5-jobber**. I testoppsettet er **Komplett DWM + Arkade 5** valgt. Den omfatter blant annet DWM-kontroller og Arkade 5-kontroller og viser 17 deljobber. Andre profiler kan ha et annet antall.

**Rediger deljobber og rekkefølge...** er for brukere som ønsker å tilpasse arbeidsflyten. Endring av standardprofilen endrer **ikke** allerede opprettede jobber.

### Mapper og Work

**Standard – enkel mappestruktur** er det anbefalte utgangspunktet. DWM viser også pakkeorientert og arkivskaperorientert oppsett. Profilen foreslår mapper for **nye** jobber; den flytter ikke eksisterende data.

Eksempel på enkel mappestruktur:

```text
<pakke>/
  source/     <- arkivuttrekket, leses
  work/
    dwm/      <- analyser og resultater
  aip/        <- ved behov
```

### Eksterne verktøy

Denne fanen brukes når DWM skal kjøre eksterne kontroller. **Arkade 5 CLI** og **Siegfried** er to forskjellige programintegrasjoner, og kontrolleres hver for seg. Åpning av fanen starter ingen analyse av arkivuttrekket.

#### Arkade 5 CLI – Noark 5 og PRONOM

DWM kan bruke Arkade 5 til **Noark 5-test** og **PRONOM-analyse**. Det er også mulig å importere tidligere Arkade-rapporter uten å ha CLI installert.

**Last ned Arkade 5 CLI:**

1. Åpne [Arkade 5 hos Nasjonalarkivet](https://arkade.nasjonalarkivet.no/).
2. Velg **Last ned Arkade 5 CLI**, ikke den vanlige skrivebordsutgaven av Arkade 5.
3. Følg nedlastingssidens eventuelle krav om identifisering eller kontaktopplysninger, og pakk ut CLI til en egnet mappe på Windows.
4. Gå tilbake til **DWM → Setup → Eksterne verktøy**. Velg `Arkivverket.Arkade.CLI.exe` med **Bla gjennom...** eller **Finn automatisk**, og klikk **Test CLI / versjon**.

Se også [Nasjonalarkivets installasjonsveiledning for Arkade 5 CLI](https://docs.arkade.nasjonalarkivet.no/no/latest/Installasjonsveiledning.html) for systemkrav og installasjon.

| Felt eller knapp | Hva gjør den? |
| --- | --- |
| **Programfil (Arkade 5 CLI)** | Viser stien til `Arkivverket.Arkade.CLI.exe`. |
| **Bla gjennom...** | Velg programfilen manuelt. |
| **Finn automatisk** | Søk etter en eksisterende installasjon. |
| **Test CLI / versjon** | Kontrollerer at programmet kan brukes, og viser versjons-/statusinformasjon. Dette kjører ikke en arkivtest. |
| **Resultat-undermappe under Work** | Angir navn på undermappen for Arkade-kjøringer fra DWM, normalt `arkade5_<ver>`. |

**Viktig:** Endring av denne resultatmappen flytter ikke tidligere resultater eller importert evidens. En kjøreprofil som bruker Arkade 5 forutsetter at CLI er tilgjengelig når de aktuelle deljobbene skal kjøres.

#### Siegfried – selvstendig filidentifikasjon (PRONOM)

Siegfried identifiserer filformater og kan brukes direkte fra DWM, uavhengig av Arkade 5. **Vi anbefaler å installere og oppdatere Siegfried gjennom SIARD Workflow Manager.** DWM finner og bruker den samme installasjonen til sine egne filformatanalyser.

| Felt eller knapp | Hva gjør den? |
| --- | --- |
| **Programfil (sf.exe)** | Valgfri programsti. Du kan velge en eksisterende `sf.exe`. |
| **Finn automatisk** | Forsøker å finne Siegfried, blant annet fra SIARD Workflow Manager. |
| **Test / versjon** | Kontrollerer Siegfried-versjonen og tilgjengelig PRONOM-signatur. |
| **Status for Siegfried** | Viser resultatet av den siste kontrollen i dialogen. |
| **Delt installasjon** | Viser om DWM har funnet en eksisterende Siegfried-installasjon. |

**Anbefalt installasjon:** Bruk [SIARD Workflow Manager – nedlastinger](https://github.com/smult/SIARD-Workflow-Manager/releases). Velg Windows-pakken **`SIARDManager-<versjon>-win64-komplett.zip`** hvis Siegfried også skal kunne installeres fra medfølgende komponenter uten internett. Alternativt kan SIARD Workflow Manager laste ned Siegfried når maskinen har nett.

1. Pakk ut og start SIARD Workflow Manager.
2. Åpne **Innstillinger → Programvare og avhengigheter** og installer eller oppdater **Siegfried** og tilhørende PRONOM-signaturer.
3. Åpne **DWM → Setup → Eksterne verktøy**, klikk **Finn automatisk** under Siegfried og deretter **Test / versjon**.

Hvis DWM ikke finner Siegfried automatisk, kan du velge `sf.exe` manuelt med **Bla gjennom...**. Se [SIARD Workflow Managers prosjekt og dokumentasjon](https://github.com/smult/SIARD-Workflow-Manager).

#### Slik kontrollerer du verktøyene

1. Klikk **Finn automatisk** for det aktuelle verktøyet, eller velg programfil med **Bla gjennom...**.
2. Klikk **Test CLI / versjon** for Arkade 5 eller **Test / versjon** for Siegfried.
3. Les statusmeldingen og velg **Lagre** hvis du har endret stiene.

**«Ikke testet i denne dialogen»** og **«PRONOM-signatur: ikke kontrollert»** betyr at kontrollen ennå ikke er utført i dette Setup-vinduet – ikke at verktøyet har feilet. En funnet programsti er heller ikke det samme som en fullført versjonstest.

Du trenger **ikke** begge verktøyene for å bruke DWM. Hvilke som behøves, avhenger av kontrollene du velger.

### Utseende og vinduer

Velg **Windows / systemfarger**, **Mørk** eller **Lys** og ønsket fargepalett. **Automatisk** plassering av popup-vinduer er et godt utgangspunkt.

### Filformatvurdering

Her velger du hvilken **kilde som brukes til vurdering** av identifiserte filformater. Dette er noe annet enn å identifisere formatet med Siegfried/PRONOM.

- **Nasjonalarkivet – datert formatliste (2026-11-10):** Vurderer identifiserte PUID-er mot en datert JSON-kopi. Et treff betyr ikke at uttrekket er godkjent.
- **Arkade 5 – RAF-220301 (historisk):** Viser historisk klassifisering fra Arkade 5. Det er ikke en kontroll mot dagens regelverk.

Bytte av vurderingsgrunnlag endrer ikke lagret identifikasjon eller historisk evidens. Lokale vedtak og konkrete leveringsavtaler kan fortsatt kreve egen vurdering. **Ingen AIP godkjennes automatisk.**

---

**For å komme i gang:** Du kan lukke Setup og gå rett til [Enkel brukerveiledning](Enkel-brukerveiledning). For jobblister og egne kjøreprofiler, se [Avansert brukerveiledning](Avansert-brukerveiledning).

[Til forsiden](Home)
