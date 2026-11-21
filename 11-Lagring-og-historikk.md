# Lagring, jobbliste og historikk

I DWM er **Source**, **Work** og **jobblistefilen** ulike begreper. Dette skillet er særlig viktig når flere jobber samles i samme kontroll.

## `.n5jobs` – én liste med flere jobber

Eksempel: `C:\Testarkiv\1599\Jobblister\1599_Testkommune_3jobber.n5jobs`.

Denne filen viser sammenhengen mellom JOB-001, JOB-002 og JOB-003. Jobblisten bør lagres før kjøring. Nye eller endrede jobber skal ikke overskrive tidligere jobber ved et utilsiktet bytte i Enkel modus.

## Work – varig jobbinformasjon og analyser

Hver jobb skal ha et relevant og kontrollert Work-område. DWM lagrer blant annet:

- Jobbdefinisjon og kjøremarkør/status der Work er autoritativt.
- Hendelses- og kjørehistorikk.
- Resultater fra deljobber, inkludert teknisk evidens og rapportgrunnlag.
- Kontrollpunkter og mellomresultater der operasjonen støtter det.

Ikke slett Work for å «rense» en jobb. Bruk en eksplisitt og forstått ny kjøring/nullstilling, og behold tidligere evidens når den er nødvendig.

## Stjerne i tittellinjen (`*`)

En stjerne betyr at DWM mener den åpne jobblisten har **endringer som ennå ikke er bekreftet lagret**. Under kjøring kan lagring pågå. Ved vellykket lagring av autoritativ Work-status **og** `.n5jobs`-indeksen skal et slikt varsel ikke bli stående som en feilaktig permanent stjerne.

Hvis lagringen av `.n5jobs` feiler mens Work-status er bevart, må avviket være synlig. Ikke tving bort markeringen ved å late som begge lagrene er oppdatert.

## Kjøring og jobblistebytte

Når en kjøring pågår, bør du ikke åpne en annen jobbliste eller endre lagringsplasseringen. Stopp/avslutt kjøringen før du prøver omkobling til en annen PC eller disk.

## Flytting mellom PC-er

Det er ikke nok at en `.n5jobs` inneholder gamle stasjonsbokstaver. Source og Work må finnes under korrekte stier på den nye maskinen, eller omkobles kontrollert. Å bytte diskbokstav manuelt uten å kontrollere Work-identitet kan gi kobling til feil jobb.

**Neste:** [[Feilsøking og kontrolliste|12-Feilsoking-og-sjekkliste]].
