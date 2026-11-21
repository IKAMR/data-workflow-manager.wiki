# Feilsøking og kontrolliste

Dette er praktisk førstelinjefeilsøking for **Enkel modus**. Bruk tekniske logger og faktiske resultater før du konkluderer om årsak.

## Vanlige situasjoner

| Situasjon | Hva du først undersøker |
|---|---|
| **Fortsett jobb er grå** | Har jobben et gyldig kontrollpunkt eller delvis gjennomført markør? Finnes korrekt Work-historikk? Kjører en annen jobb? |
| **Nullstill er grå** | Er jobben allerede helt ny/klar uten kjørehistorikk, eller pågår kjøring? |
| **Nedtrekkslisten åpnes langt fra feltet** | Kontroller DWM-versjon, skjermskalering, aktivt tema og om samme problem opptrer i Setup og «Bytt uttrekk». Dokumenter med skjermbilde. |
| **Stjerne etter fullført kjøring** | Er `.n5jobs` faktisk skrevet? Se etter lagringsadvarsler i logg; kontroller Work-status og jobb-ID. |
| **Siegfried bruker lang tid** | Se antall identifiserte filer, siste faktiske melding og kontrollpunkt. Ikke nullstill uten begrunnelse. |
| **En jobb stanser i en 3-jobbskjøring** | Kontroller om første tekniske feil stoppet sekvensen. Ikke anta at senere jobber er kjørt. |
| **Arkade 5 CLI ikke tilgjengelig** | Kontroller verktøysti og versjon under Setup → Eksterne verktøy. |
| **Ukjent eller frakoblet Work** | Kontroller riktig disk/nettverk og varig Work-tilknytning. Ikke velg vilkårlig annen jobbmappe. |
| **100 %, men mange funn** | Det er normalt mulig: teknisk kjøring fullført, faglige funn må vurderes. |
| **Kjøreprofil viser færre enn 17 deljobber** | Sammenlign valgte kontroller og profil. 17 er eksempel for komplett arbeidsflyt, ikke et krav for alle profiler. |

## Hva bør følge en feilrapport?

1. DWM-versjon og brukt gren, for eksempel `v0.2.4-a2`.
2. Jobblistens navn og aktuell **JOB-ID** (anonymiser eller bruk testdata).
3. Hva du klikket, forventet resultat og faktisk resultat.
4. Skjermbilde av avviket og relevante **Kjøredetaljer**.
5. Teknisk logg/utdata fra **Work** ved behov – undersøk innholdet før deling.
6. Om jobben hadde fullførte deljobber, kontrollpunkt eller tidligere feilet status.

## Sluttkontroll for tre testuttrekk

- [ ] Tre jobber registrert i samme `.n5jobs`
- [ ] Alle tre har riktig Source/Work
- [ ] Kjør alle klare lister riktig rekkefølge
- [ ] Kjørestatus følger faktisk kjørende JOB-ID
- [ ] Kjøredetaljer viser planlagt arbeidsflyt
- [ ] Hver jobb har egen sluttstatus, rapporter og historikk
- [ ] Etterbehandling og KS-utkast er med når profilen krever det
- [ ] Avvik/funn er synlige uten automatisk faglig godkjenning
- [ ] Endringer er lagret uten vedvarende feilaktig `*`

**Videreutvikling:** Avansert modus, teknisk sporing av resultat-/evidenskilder og senere arkivfaglige emner legges til i en fremtidig Wiki-del.

**Tilbake:** [[Forside|Home]].
