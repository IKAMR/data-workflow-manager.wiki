# Data Workflow Manager – brukerveiledning

**Data Workflow Manager (DWM)** er et arbeidsverktøy for å kontrollere digitale arkivuttrekk gjennom en definert arbeidsflyt, dokumentere tekniske resultater og forberede faglig vurdering.

Denne første Wiki-utgaven dekker **Enkel modus**, fra Setup til én jobb og videre til en jobbliste med tre uttrekk. **Avansert modus dokumenteres senere.** Eksemplene bygger på et helt fiktivt arkivdepot og **1599 Test kommune**. Ingenting på disse sidene er ekte arkiv- eller persondata.

> **Viktig:** *Ferdig – 100 %* betyr at de planlagte tekniske deljobbene er fullført. Det betyr **ikke** at uttrekket er godkjent for depot eller at alle tester er bestått. Resultatene må gjennomgås og vurderes faglig.

## START HER: DWM med skjermbilder

**[[DWM for nybegynnere - fem forklarte skjermbilder|00-DWM-med-bilder]]** er den visuelle inngangen til denne Wiki-en. Den bruker nummererte markeringer, piler og forklaringer fra et faktisk DWM-vindu, med navn og stier byttet til **1599 Test kommune**.

Begynn med [[Oppstart og Setup med bilder|B01-Oppstart-og-Setup-med-bilder]] og fortsett med [[en jobb|B02-En-jobb-med-bilder]], [[tre jobber|B03-Tre-jobber-med-bilder]] og [[resultater og faglig vurdering|B04-Resultater-med-bilder]].

> **Bildestatus:** Dette er en første visuell versjon med utsnitt fra **v0.2.4-a3**, som også gjelder hovedvisningen i a4. Bilder av selve Setup-dialogen, Source/Work-dialogene, aktiv kjøring og Kjøredetaljer kommer senere. Ingen ekte arkivdata er med i bildene.

## Les veiledningen i denne rekkefølgen

1. [[Eksempelkommune og testuttrekk|01-Testkommune-og-eksempeldata]]
2. [[Installasjon og oppstart|02-Installasjon-og-oppstart]]
3. [[Setup og verktøy|03-Setup]]
4. [[Forbered Source, Work og jobbliste|04-Source-Work-og-jobbliste]]
5. [[Start én jobb i Enkel modus|05-En-jobb-i-Enkel-modus]]
6. [[Tre jobber i Enkel modus|06-Tre-jobber-i-Enkel-modus]]
7. [[Kjøreprofiler og 17 deljobber|07-Kjoreprofiler-og-deljobber]]
8. [[Kjøring og Kjøredetaljer|08-Kjoring-og-Kjoredetaljer]]
9. [[Fortsett, nullstill og kjør på nytt|09-Fortsett-nullstill-og-kjor-pa-nytt]]
10. [[Resultatvisninger og kvalitetssikring|10-Resultater-og-faglig-vurdering]]
11. [[Lagring og historikk|11-Lagring-og-historikk]]
12. [[Feilsøking og kontrolliste|12-Feilsoking-og-sjekkliste]]

## Kort arbeidsflyt

```text
Setup og eksterne verktøy
    -> Velg Source (uttrekk)
    -> Velg Work (arbeidsmappe)
    -> Velg kjøreprofil / kontroller
    -> Lagre jobbliste (.n5jobs)
    -> Førkontroll / godkjenne Work
    -> Start kontroll / Kjør alle klare
    -> Følg 17 deljobber i Kjøredetaljer
    -> Resultatvisninger og Veiledet KS
    -> Faglig vurdering og rapportutkast
```

## Hva Wiki-en ikke gjør

- Den inneholder **ikke** faktiske arkivuttrekk, dokumenter, logger, passord eller arbeidsmapper.
- Den genererer ikke et syntetisk Noark 5-uttrekk; navn, mengder og funntall er illustrative.
- Den erstatter ikke Noark 5-standarden, Arkade 5-resultater eller arkivfaglig vurdering.
- Den beskriver ikke Avansert modus ennå.

**Programvare og kildekode:** [IKAMR/data-workflow-manager](https://github.com/IKAMR/data-workflow-manager).

*Tekstgrunnlaget er fra DWM v0.2.4-a2. De nye, anonymiserte skjermbildene er fra v0.2.4-a3; a4 forbedrer blant annet Kjøredetaljer.*
