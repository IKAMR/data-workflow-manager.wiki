# Avansert modus: Jobber og jobblister

| [← Avansert modus](Avansert-brukerveiledning) | [↑ Forsiden](Home) | [↓ Nederst](#videre) | [Kjøreprofiler →](Avansert-kjoreprofiler-og-deljobber) |
| :---: | :---: | :---: | :---: |

En **jobbliste** (`.n5jobs`) samler én eller flere jobber. Hver jobb har egen Source, Work, arbeidsflyt og status. Du kan opprette tre jobber i Enkel modus og deretter se **alle tre samlet** i Avansert modus.

## Finn riktig jobb

1. Åpne en eksisterende `.n5jobs` eller bruk jobblisten som allerede er aktiv.
2. Finn **JOB-001**, **JOB-002** eller **JOB-003** i jobboversikten.
3. Velg en jobb og kontroller at uttrekkets **Source**, tilhørende **Work** og kjørestatus stemmer.
4. Åpne arbeidsflyten eller [Resultatvisninger](Resultatvisninger) for den valgte jobben.

Det er **ikke** nødvendig å opprette en ny jobbliste når du bytter mellom Enkel og Avansert modus.

## Source, Work og `.n5jobs` er forskjellige ting

| Begrep | Inneholder | Viktig å vite |
| --- | --- | --- |
| **Source** | Originalt Noark 5-uttrekk | Skal ikke brukes til rapport- eller mellomlagring |
| **Work** | Jobbstatus, logger, kontrollresultater, evidens og rapporter | Eget kontrollert område per jobb |
| **`.n5jobs`** | Lagret jobbliste og kontrolloppsett | Kan peke på flere selvstendige jobber |

Lagre jobblisten før store kjøringer. En `*` i tittellinjen kan indikere endringer som ikke er lagret. Kontroller eventuelle lagringsfeil i stedet for å anta at Work-status og `.n5jobs` alltid er synkronisert.

## Ved flytting mellom maskiner

En jobbliste kan inneholde stier med eldre stasjonsbokstaver. Kontrollér både Source og Work før ny kjøring dersom diskene har byttet bokstav, blitt flyttet eller ligger på et nettverksområde. Ikke velg en vilkårlig Work-mappe bare for å fjerne en feil.

Ikke slett Work for å nullstille en jobb: historikk og tidligere evidens kan fortsatt være relevante. Se [Fortsett, nullstill og kjør på nytt](Fortsett-nullstill-og-kjor-pa-nytt).

## Videre

| [← Avansert modus](Avansert-brukerveiledning) | [↑ Til toppen](#) | [⌂ Temaoversikt](Avansert-brukerveiledning) | [Kjøreprofiler →](Avansert-kjoreprofiler-og-deljobber) |
| :---: | :---: | :---: | :---: |
