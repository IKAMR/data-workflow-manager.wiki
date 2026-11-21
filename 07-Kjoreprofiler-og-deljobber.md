# Kjøreprofiler og 17 deljobber

DWM har kjøreprofiler for ulike kontrollomfang. I Enkel modus finnes knappen **Kjøreprofil…**, fire vanlige kontrollvalg og valg for rekkefølge/etterbehandling.

## Fire synlige kontrollvalg

1. **DWM – Noark 5-test og depotrapport**
2. **Siegfried – PRONOM filidentifikasjon**
3. **Arkade 5 CLI – Noark 5-test**
4. **Arkade 5 CLI – PRONOM-analyse**

De fire avkryssingene er en forenklet inngang til en større arbeidsflyt. Antall og innhold i deljobbene avhenger av valgt profil. Ikke anta at fire avkryssinger betyr bare fire operasjoner.

## Eksempel: komplett arbeidsflyt med 17 deljobber

Listen nedenfor gjengir deljobbnavnene fra DWM-kjøringens Kjøredetaljer. Nummerrekkefølgen er viktig når et problem skal undersøkes.

| Nr. | Deljobb | Formål i arbeidsflyten |
|---:|---|---|
| 1 | Metadataoversikt | Les og oppsummer uttrekksmetadata |
| 2 | Valider XML mot XSD | Teknisk skjemakontroll |
| 3 | Analyse arkivstruktur.xml | Les og analyser Noark 5-strukturen |
| 4 | Noark 5 XPath-tester 2026 | Strukturelle og semantiske kontroller |
| 5 | Siegfried – PRONOM filidentifikasjon | Identifiser dokumentfilformater |
| 6 | Noark 5-analyse: arkiv og arkivdel | Arkiv-/arkivdelvurderinger |
| 7 | Noark 5 U1 – samlet opptelling | Supplerende opptelling |
| 8 | Noark 5 XPath-regresjon 2026 | Kontroller XPath-regresjon |
| 9 | Arkade 5 – Noark 5-test | Ekstern Noark 5-kontroll |
| 10 | Arkade 5 – PRONOM-analyse | Ekstern format-/PRONOM-kontroll |
| 11 | Finn/importer Arkade 5-resultater | Hent inn tilgjengelige eksterne funn |
| 12 | Kanonisk Noark 5-evidens [A210] | Samle kanonisk evidens |
| 13 | Koble Arkade/Siegfried-evidens [A220] | Koble kilder og funn |
| 14 | Kontroller evidensdekning [A230] | Avdekk dokumentasjonsgap |
| 15 | Noark 5 views/compositions | Bygg resultatvisninger |
| 16 | Noark 5 depotvalideringsrapport | Generer rapportgrunnlag |
| 17 | Forbered KS-grunnlag (utkast) [A260] | Forbered faglig kvalitetskontroll |

## Endre rekkefølge

**Endre rekkefølge på deljobber…** bør brukes bare når det er nødvendig og avhengighetene er forstått. DWM har avhengighetsregler for etterbehandling, særlig A210–A260. Ikke flytt en evidensjobb foran kontroller som produserer evidensen.

## Lagre profiler

Endring av en innebygd profil kan føre til en **navngitt egendefinert kopi**. Lagre gjennom Setup når det er et globalt profilvalg, og lagre jobblisten når det er en endring på en bestemt jobb. Allerede kjørte jobber skal ikke få nye arbeidsflyter uten eksplisitt handling.

**Neste:** [[Følge kjøringen|08-Kjoring-og-Kjoredetaljer]].
