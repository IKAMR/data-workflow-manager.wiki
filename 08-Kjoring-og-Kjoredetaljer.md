# Følg kjøring i Enkel modus

Når en jobb kjører, viser DWM **Kjørestatus** øverst i hovedvinduet. Når du bruker **Kjør alle klare**, skal denne statusen følge **den faktisk kjørende jobben**, ikke en tidligere valgt jobb.

## Hovedvinduet

Følg særlig med på:

- `JOB-001 · Kjører · 24 % fullført (4 av 17 deljobber fullført)` – eksempel på **samlet fremdrift**.
- `Aktiv deljobb 5 av 17: Siegfried – PRONOM filidentifikasjon` – **hvilken deljobb** som kjører.
- Egen fremdriftslinje for aktiv deljobb, eksempelvis `200 av 704 filer analysert`.
- `Tid siden faktisk kjøremelding` – tiden siden forrige **reelle statusmelding**, ikke en animert indikator.
- `Siste melding` – siste observerte tilbakemelding fra motoren.

Tallene ovenfor er illustrative og endrer seg under kjøring.

## Kjøredetaljer

Åpne **Kjøredetaljer…**. Vinduet har tre sentrale deler:

1. **Deljobblisten**, normalt med alle 17 operasjoner. Status som `Ikke startet`, `Kjører`, `Fullført` og eventuelle feil skal være konsistent med løpende kjøring.
2. **Hendelser og resultatfiler**, med tidspunkt, deljobb, kjørekontekst og teknisk status.
3. **Kjørelogg**, som viser START/OK/FEIL og meldinger.

Dra skillene i vinduet for å gi mer plass til deljobblisten. I et ferdig uttrekk kan historiske resultater og løpende detaljer avvike i presentasjonsform; sjekk selve loggen ved tvil.

## Kjøreliste med tre jobber

Ved `Kjør alle klare (3)` skal du se rekkefølgen JOB-001 → JOB-002 → JOB-003. DWM starter neste først når forrige har returnert uten stoppende teknisk feil.

## Ved langvarige operasjoner

En Noark 5-kontroll av store XML-filer eller hundretusenvis av dokumenter kan bruke lang tid. Skill mellom **ingen ny UI-melding** og en faktisk stopp. Ikke nullstill en stor jobb bare fordi fremdriftslinjen står stille noen minutter. Bruk logg, prosessaktivitet og eventuelle kontrollpunkter for å vurdere videre handling.

**Neste:** [[Fortsett og nullstill|09-Fortsett-nullstill-og-kjor-pa-nytt]].
