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

Bruk **Finn automatisk** og **Test / versjon** for å kontrollere programmene når du skal bruke dem. **Arkade 5 CLI** og **Siegfried (PRONOM)** er separate verktøy. Siegfried kan være tilgjengelig fra en eksisterende SIARD Workflow Manager-installasjon.

Du trenger ikke konfigurere alle eksterne verktøy for å åpne DWM.

### Utseende og vinduer

Velg **Windows / systemfarger**, **Mørk** eller **Lys** og ønsket fargepalett. **Automatisk** plassering av popup-vinduer er et godt utgangspunkt.

### Filformatvurdering

Her velger du hvilket grunnlag DWM skal bruke når filformater **vurderes**. Dette er forskjellig fra selve filformatidentifikasjonen med Siegfried/PRONOM. Valget innebærer ikke at uttrekk eller AIP godkjennes automatisk.

---

**For å komme i gang:** Du kan lukke Setup og gå rett til [Enkel brukerveiledning](Enkel-brukerveiledning). For jobblister og egne kjøreprofiler, se [Avansert brukerveiledning](Avansert-brukerveiledning).

[Til forsiden](Home)
