# Setup – grunninnstillinger

Åpne **Setup…** øverst i DWM før første kontroll. Setup gjelder applikasjonens felles innstillinger, mens valg av faktisk uttrekk og tilhørende Work gjøres for hver jobb i Enkel modus.

## Oppstart og profil

- Velg ønsket **Arbeidsprofil**, for eksempel **Depot – produksjonslinje**.
- Velg om DWM normalt skal åpne **Kontroll → Enkel modus**, startsiden eller sist brukte visning.
- Lagre endringene i Setup. Oppstartssiden er ikke det samme som jobblisten.
- **Tilbakestill oppstart…** endrer bare oppstartsvalgene; **Tilbakestill alle Setup-innstillinger…** påvirker flere innstillinger, inkludert lagrede verktøystier. Bruk disse funksjonene med omtanke.

## Eksterne verktøy

Under **Eksterne verktøy** kontrolleres:

| Verktøy | Oppgave | Hva kontrolleres? |
|---|---|---|
| **Arkade 5 CLI** | Noark 5-test og PRONOM-analyse | Programfil (for eksempel `Arkivverket.Arkade.CLI.exe`), verktøystatus og resultatoppsett |
| **Siegfried** | Uavhengig PRONOM-identifikasjon av filer | `sf.exe`, versjon og signaturinformasjon |

DWM kan finne Siegfried installert gjennom SIARD Workflow Manager. Bruk **Test / versjon** der Setup tilbyr det, og kontroller at programmet får respons. Verktøystiene må stemme på datamaskinen som skal gjennomføre kjøringen.

## Arbeidsflyt og standardprofil

I **Setup → Arbeidsflyt** kan en standardprofil velges for nye jobber. Aktuelle innebygde profiler omfatter **Standard DWM**, **Avansert DWM** og **Komplett DWM + Arkade 5**. Se [[Kjøreprofiler og deljobber|07-Kjoreprofiler-og-deljobber]].

- Profilvalget er en **mal for nye jobber**; det endrer normalt ikke arbeidsflyten på allerede registrerte uttrekk.
- I Enkel modus er det også egne avkryssinger for de fire vanlige kontrollene.
- Egendefinert rekkefølge og etterbehandling bør først endres når man vet hvilke avhengigheter som gjelder.

## Utseende og vinduer

Velg eventuelt Windows-/systemfarger, mørk eller lys visning. Dette påvirker presentasjonen, **ikke** Noark 5-kontrollene. Lagre Setup før du lukker dialogen.

## Midlertidige filer og lagringskapasitet

På store uttrekk er ledig plass, I/O-ytelse og valgt temp-/Work-disk viktige. Bruk en disk med kapasitet og tilgang som er egnet for arbeidslasten. Ikke legg Work inn i Source eller motsatt. Kontroller konkret oppsett i den aktuelle DWM-installasjonen.

## Kontroll før første jobb

- [ ] Riktig arbeidsprofil
- [ ] Riktig oppstart/Enkel modus
- [ ] Arkade 5 CLI kontrollert dersom valgt
- [ ] Siegfried kontrollert dersom valgt
- [ ] Work og eventuelle temp-områder har ledig plass
- [ ] Setup lagret

**Neste:** [[Source, Work og jobbliste|04-Source-Work-og-jobbliste]].
