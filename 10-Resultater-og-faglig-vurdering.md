# Resultatvisninger og faglig kvalitetssikring

Når arbeidsflyten er ferdig, går arbeidet videre til **faglig vurdering**. Klikk **Se resultatvisninger…** eller **Kvalitetssikring / rapport…** fra valgt jobb i Enkel modus.

## Veiledet KS

Vinduet **Kvalitetssikring og godkjenningsrapport – UTKAST** kan ha faner:

- **Veiledet KS** – undersøk ett funn om gangen med kildegrunnlag.
- **Funn og vurderinger** – oversikt og registrerte vurderinger.
- **Alle tester** – tekniske kontroller og resultater.
- **Arkivdeler** – fordeling og vurdering per arkivdel.
- **Kilder og evidens** – sporbarhet til rapporter og XML-kontekst.
- **Rapportutkast** – grunnlag for videre kvalitetssikring/godkjenning.

## Eksempel fra 1599 Test kommune

Fiktive funn for JOB-001:

| Type | Antall | Eksempel på vurderingsspørsmål |
|---|---:|---|
| Noark 5-metadatakontroller | 4 | Hvilken bestemmelse og metadataverdi gjelder? |
| DWM-avleveringskontroller | 6 | Kreves korrigering eller dokumentasjon? |
| PRONOM-identifikasjon | 2 | Kan filformatet identifiseres sikkert? |
| Arkade 5-resultater | 3 | Hvor ligger den konkrete kilde-XML-linjen? |
| **Totalt eksempel** | **15** | **0 faglig vurdert ved oppstart av KS** |

Dette er **illustrative tall**, ikke faktiske funn i en Noark 5-kontroll.

## En systematisk vurdering per funn

1. Velg et funn og les **kilde**, **nivå**, **kontroll-ID** og **registrert verdi**.
2. Se på eventuell kobling til `arkivstruktur.xml` og XML-linjer. Linjenummer alene gir ikke nødvendigvis entydig objektidentitet; kontroller XML-kontekst og objektidentifikator.
3. Kontroller hvilken **Noark-versjon** og hvilke krav/standardverdier vurderingen gjelder.
4. Registrer **faglig status** og begrunnelse der dette er aktuelt.
5. Gjenta for øvrige funn og relevante arkivdeler.
6. Lag eller oppdater **Rapportutkast** etter at kontrollene er gjennomgått.

## Teknisk status beholdes

En Arkade-feil blir ikke automatisk «OK» fordi en saksbehandler vurderer den som akseptabel eller dokumentert. DWM skal skille **registrert teknisk teststatus** fra **faglig vurdering**.

## Etter fullført arbeidsflyt

- [ ] Alle ønskede deljobber fullført eller avvik håndtert
- [ ] Tekniske feilmeldinger og deljobbhistorikk kontrollert
- [ ] KS-funn gjennomgått og kommentert
- [ ] Relevante arkivdeler vurdert
- [ ] Evidenskilder kontrollert
- [ ] Rapportutkast generert og gjennomlest

**Neste:** [[Lagring og historikk|11-Lagring-og-historikk]].
