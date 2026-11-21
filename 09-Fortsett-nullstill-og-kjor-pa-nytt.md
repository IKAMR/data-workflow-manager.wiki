# Fortsett jobb, Nullstill jobb og kjør på nytt

Disse tre handlingene har **forskjellig virkning** og må ikke forveksles. Funksjonene beskrives for DWM v0.2.4-a2 og nyere.

| Handling | Når passer den? | Hva skjer med tidligere deljobber? |
|---|---|---|
| **Fortsett jobb** | Ved gyldig kontrollpunkt eller delvis/feilet jobb med gjenopptakelsesgrunnlag | Beholder fullførte deljobber og fortsetter ved lagret posisjon |
| **Nullstill jobb** | Når en valgt jobb bevisst skal startes fra deljobb 1 | Nullstiller status/markør, men sletter ikke gamle resultatfiler |
| **Kjør kontroll på nytt** | Ny komplett kjøring etter behov og bekreftelse | En ny kjøring fra begynnelsen; eksisterende filer håndteres etter motorens regler |

## Fortsett jobb

1. Velg riktig JOB-ID i **Bytt uttrekk**.
2. Se etter **Fortsett jobb** under trinn 3 i Enkel modus.
3. Kontroller at Source og den opprinnelige Work-mappen er tilgjengelige.
4. Åpne **Kjøredetaljer** og kontroller hvor mange deljobber som faktisk er fullført.
5. Bruk **Fortsett jobb** og bekreft når DWM spør.

Eksempel: Hvis JOB-001 har fire fullførte deljobber og stoppet i Siegfried, er hensikten å starte ved **deljobb 5**, ikke kjøre metadataoversikt, XSD og XPath om igjen. Siegfrieds interne gjenopptakelse for dokumenter er en egen mekanisme og forutsetter gyldig kontrollpunkt.

Knappen kan være deaktivert når jobben er ferdig, når ingen gyldig markør finnes, når Work-historikken ikke kan verifiseres, eller når en jobb allerede kjører.

## Nullstill jobb

1. Velg riktig uttrekk.
2. Kontroller at **ingen jobb kjører**.
3. Klikk **Nullstill jobb**.
4. Les bekreftelsen og kontroller valgt JOB-ID.
5. Ved bekreftet nullstilling settes jobben til **Klar**, 0 % og deljobb 1.

Nullstill er **ikke en slett-funksjon**. Tidligere logger, Work-resultater og historikk er fortsatt relevante og må ikke behandles som om de aldri eksisterte.

## Ved tre jobber

Fortsett og Nullstill gjelder **bare den valgte jobben**. JOB-002 og JOB-003 skal beholde sin egen status og historikk når JOB-001 nullstilles eller fortsettes.

**Viktig:** Test nullstilling på et lite testuttrekk før slike handlinger brukes på store, langvarige kjøringer.
