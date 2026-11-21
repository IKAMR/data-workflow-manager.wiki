# 2. Opprett og kjør en jobb - med bilder

**Mål:** Registrer ett Noark 5-uttrekk fra 1599 Test kommune, velg riktig Work og kontroller før start. Alle filstier er **fiktive eksempler**.

## 1 - Velg Source

![Trinnene Velg uttrekk, Arbeidsmappe, Kontroller og Kjøreprofil](./images/03-trinnene.png)

[Se bilde 3 i full størrelse](./images/03-trinnene.png)

Klikk **1. Velg uttrekk**. Velg roten til uttrekket, for eksempel:

```text
D:\Testarkiv\1599\Source\1599_001_TestSak_Sakarkiv
```

Source er originalgrunnlaget og skal **ikke** endres av DWM. Kontroller at du har valgt riktig uttrekk, ikke en tilfeldig undermappe eller en `info.xml` som tilhører en annen jobb.

## 2 - Velg Work

Klikk **2. Arbeidsmappe**. Velg et område som kan lagre analyser, logger, rapporter og mellomresultater, for eksempel:

```text
F:\DWM-Work\1599\1599_001
```

Hver jobb skal ha **sin egen Work**. Ikke legg Work i Source, og ikke la to ulike jobber utilsiktet skrive til samme arbeidsmappe.

## 3 - Kontroller og kjør

Klikk **3. Kontroller / kjør**. Åpne eventuelt **Kjøreprofil...** og kontroller at forventede deljobber er valgt. Bruk en etablert profil dersom du ikke har en faglig grunn til å endre rekkefølgen.

![Valg av kontroller og automatisk åpning av vinduer](./images/04-kontrollvalg.png)

[Se bilde 4 i full størrelse](./images/04-kontrollvalg.png)

Ved vanlig komplett kjøring kan du velge **DWM Noark 5**, **Siegfried**, **Arkade 5 Noark 5** og **Arkade 5 PRONOM**, og beholde etterbehandling som hører profilen til. Ikke anta at fire avkryssinger betyr bare fire deljobber: en komplett profil kan ha **17 deljobber**.

Marker gjerne **Åpne Kjøredetaljer ved start** og **Åpne kjørelogg ved start**. Det gir bedre innsyn under kjøring.

## 4 - Lagre og start

Når dette er første jobb i en ny jobbliste, velger du hvor `.n5jobs` skal lagres og kontrollerer at JOB-001 har status **Klar**. Klikk deretter **Start kontroll** og les eventuell førkontroll.

> På skjermbildet står det **Kjør kontroll på nytt** fordi den avbildede jobben allerede er fullført. **Ikke trykk denne knappen bare for å se resultatene.** En ny, ukjørt jobb skal vise startalternativet.

## Sjekk at du er på rett vei

- [ ] Riktig Source-uttrekk, ikke bare en løs `info.xml`.
- [ ] Egen Work-mappe for JOB-001.
- [ ] Riktig kjøreprofil og kontrollvalg.
- [ ] Jobblisten er lagret med filendelsen `.n5jobs`.
- [ ] DWM viser status og fremdrift under kjøring.

**Neste:** [[3. Registrer tre jobber|B03-Tre-jobber-med-bilder]]. Se også [[detaljert veiledning for en jobb|05-En-jobb-i-Enkel-modus]].
