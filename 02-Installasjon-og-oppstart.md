# Installasjon og oppstart

Denne siden gjelder Windows med en lokalt tilgjengelig kopi av DWM. Den faktiske installasjonsmetoden kan variere mellom utviklingsversjoner og brukermiljø.

## 1. Forutsetninger

- Python-versjon som støttes av den aktuelle DWM-versjonen.
- Prosjektfilene fra [DWM-repositoriet](https://github.com/IKAMR/data-workflow-manager), hentet fra ønsket gren/versjon.
- PySide6 og øvrige pakker i prosjektets `requirements`-filer.
- Arkade 5 CLI og Siegfried (`sf.exe`) dersom disse kontrollene skal kjøres.
- Leseadgang til Source og skriveadgang til valgt Work.

## 2. Eksempel på oppstart

Åpne PowerShell i roten av en allerede hentet DWM-mappe, for eksempel:

```powershell
cd C:\prog\data-workflow-manager\v0.2.4-alpha
.\start.bat
```

Startfilnavnet og Python-miljøet må samsvare med den utgaven som faktisk er installert. Se også `README.md` og prosjektets `requirements-gui.txt`.

## 3. Velg Enkel modus

I hovedvinduet:

1. Kontroller at **Data Workflow Manager** åpnes uten oppstartsfeil.
2. Velg eller behold arbeidsprofilen **Depot – produksjonslinje** hvis dette er ønsket arbeidsprofil.
3. Åpne **Kontroll → Enkel modus**. I enkelte oppsett er dette standard startside.
4. Kontroller at du ser **Kontroller et arkivuttrekk** med trinnene **1. Velg uttrekk**, **2. Arbeidsmappe**, **3. Kontroller / kjør** og **Oversikt**.

## 4. Ikke start med produksjonsdata

Prøv gjerne først eksempelet **1599 Test kommune** i en isolert testmappe. Deretter kan samme arbeidsmåte benyttes på godkjente arkivuttrekk i depotet.

**Neste:** [[Setup|03-Setup]].
