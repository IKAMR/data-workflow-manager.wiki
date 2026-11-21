# 1599 Test kommune – fiktive eksempler

Alle kommuner, arkivsystemer, systemidentiteter, datoer, dokumentmengder, mapper og funn på denne Wiki-en er **oppdiktet**. **1599 Test kommune** er et illustrerende kommunenavn/nummer, ikke et påstått reelt organisasjonsnummer eller en offentlig arkivskaper.

## Eksempel: tre Noark 5-uttrekk

| Jobb | Uttrekk | Arkivperiode | Mapper | Registreringer | Filer |
|---|---|---|---:|---:|---:|
| JOB-001 | `1599_001_TestSak_Sakarkiv` | 2020–2025 | 184 | 920 | 1 650 |
| JOB-002 | `1599_002_TestSak_Byggesak` | 2015–2024 | 98 | 520 | 940 |
| JOB-003 | `1599_003_TestSak_Planarkiv` | 2005–2023 | 320 | 1 720 | 3 400 |

Tallene er eksempler, **ikke analyseresultater**. I en faktisk kontroll kommer antall mapper, registreringer, dokumenter og feil fra uttrekket og de kjørte kontrollene.

## Eksempel på dokumentasjon i uttrekk

Et Noark 5-uttrekk kan inneholde blant annet:

```text
1599_001_TestSak_Sakarkiv/
    info.xml
    arkivstruktur.xml
    DOKUMENT/
        ... dokumentfiler ...
```

Mappestrukturen varierer mellom godkjente uttrekk. Pek på **den faktiske uttrekksroten** som DWM skal kontrollere, ikke på en tilfeldig dokumentmappe eller bare en løs `info.xml`. DWM skal identifisere Source og tilhørende Work for riktig jobb.

## Fiktive faglige funn til veiledningen

Eksempler på mulige resultater:

| Eksempelkode | Observasjon | Mulig oppfølging |
|---|---|---|
| `TEST-N5-001` | Registrering mangler forventet metadata | Kontroller kildeelement og arkivfaglig krav |
| `TEST-N5-002` | En dokumentfil identifiseres ikke av PRONOM | Undersøk filformat og filtilstand |
| `TEST-N5-003` | Arkade 5 rapporterer statusverdi for en sak/mappe | Åpne kildebelegget og vurder mot riktig Noark-versjon |
| `TEST-N5-004` | Periodedatoer bør vurderes | Sammenhold uttrekk, journalperiode og arkivdeler |

Disse `TEST-`-kodene er **ikke virkelige DWM- eller Arkade-test-ID-er**. De skal ikke forveksles med eksempelvis N5.15, M052 eller DWM-avleveringskoder som kan forekomme i faktiske rapporter.

## Ingen ekte data i GitHub

Ikke legg `.n5jobs` fra produksjon, faktisk `info.xml`, faktiske dokumentfiler eller Work-logg med sensitive opplysninger i Wiki-en. Legg bare inn generiske beskrivelser og eventuelt skjermbilder med fiktive eller anonymiserte verdier.

**Neste:** [[Installasjon og oppstart|02-Installasjon-og-oppstart]].
