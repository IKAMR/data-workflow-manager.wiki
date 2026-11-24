# Avansert modus: Kjøreprofiler og deljobber

| [← Jobber og jobblister](Avansert-jobber-og-jobblister) | [↑ Forsiden](Home) | [↓ Nederst](#videre) | [Fortsett eller nullstill →](Fortsett-nullstill-og-kjor-pa-nytt) |
| :---: | :---: | :---: | :---: |

En **kjøreprofil** bestemmer hvilke kontroller og etterbehandlingsoppgaver som inngår i en jobb. I Enkel modus vises fire hovedvalg; i Avansert modus kan du se hele operasjonsrekken. Antallet varierer med profilen.

## Eksempel: 17 deljobber

Denne listen er hentet fra den dokumenterte kjøringen med DWM, Siegfried og begge Arkade 5 CLI-kontrollene. **Dette er ikke en obligatorisk rekkefølge for alle jobber.**

| Nr. | Deljobb | Hensikt |
| ---: | --- | --- |
| 1 | Metadataoversikt | Kartlegg uttrekksmetadata |
| 2 | Valider XML mot XSD | Kontroller XML-skjema |
| 3 | Analyse arkivstruktur.xml | Undersøk arkivstrukturen |
| 4 | Noark 5 XPath-tester 2026 | Kjør XPath-kontroller |
| 5 | Siegfried – PRONOM filidentifikasjon | Identifiser dokumentfilformat |
| 6 | Noark 5-analyse: arkiv og arkivdel | Analyser arkiv og arkivdeler |
| 7 | Noark 5 U1 – samlet opptelling | Beregn supplerende opptelling |
| 8 | Noark 5 XPath-regresjon 2026 | Kontroller XPath-regresjon |
| 9 | Arkade 5 – Noark 5-test | Kjør ekstern Noark 5-kontroll |
| 10 | Arkade 5 – PRONOM-analyse | Kjør ekstern formatkontroll |
| 11 | Finn/importer Arkade 5-resultater | Hent inn Arkade-resultater |
| 12 | Kanonisk Noark 5-evidens [A210] | Samle evidens |
| 13 | Koble Arkade/Siegfried-evidens [A220] | Koble kilder og resultater |
| 14 | Kontroller evidensdekning [A230] | Kontroller dokumentasjonsdekning |
| 15 | Noark 5 views/compositions | Bygg resultatvisninger |
| 16 | Noark 5 depotvalideringsrapport | Bygg depotrapport |
| 17 | Forbered KS-grunnlag (utkast) [A260] | Forbered faglig vurdering |

## Tilpass arbeidsflyten med omtanke

- **Setup → Arbeidsflyt** angir standard kjøreprofil for *nye* jobber. Allerede registrerte jobber får ikke automatisk en ny arbeidsflyt.
- **Endre rekkefølge på deljobber** brukes når det er nødvendig. Evidens- og etterbehandlingsoppgaver har avhengigheter; de skal ikke flyttes foran oppgavene som lager kildematerialet.
- Lagre endringer i den aktuelle jobblisten. Kontroller jobbens Kjøredetaljer før du starter igjen.

**Fire avkryssede hovedkontroller betyr ikke fire deljobber.** En komplett profil kan ha 17; et annet valg kan gi færre.

## Videre

| [← Jobber og jobblister](Avansert-jobber-og-jobblister) | [↑ Til toppen](#) | [⌂ Temaoversikt](Avansert-brukerveiledning) | [Fortsett eller nullstill →](Fortsett-nullstill-og-kjor-pa-nytt) |
| :---: | :---: | :---: | :---: |
