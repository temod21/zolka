# Datamodell

Zolka skiller mellom seks hovedområder.

## 1. Artskunnskap — `species`
Generelle fakta og forsiktige stellprofiler for en botanisk art. Dette er ikke en logg for et bestemt individ.

Eksempel:
```json
{
  "id": "zelkova-serrata",
  "botanicalName": "Zelkova serrata",
  "commonNames": ["Japansk alm"],
  "careProfile": {
    "moistureStrategy": "evenly-moist",
    "notes": "Vurder faktisk fuktighet og vekstfase."
  }
}
```

## 2. Individ — `plants`
Én fysisk plante. Refererer til art, miljø og beholder.

## 3. Miljø — `environments`
Rom, sone eller hylle med forhold som temperatur, lys og luftbevegelse.

## 4. Beholder og substrat — `containers`, `substrateRecipes`, `substrateBatches`
Oppskrift er ikke det samme som den faktiske blandingen som ble brukt. Batchen kan ha egne notater og målinger.

## 5. Hendelser — `events`
Append-only historikk: fuktkontroll, vanning, ompotting, flytting, beskjæring og observasjon. Korrigeringer skal registreres som nye hendelser i stedet for å slette historikken.

## 6. Eksterne kildeoppslag — `research`
Eksterne oppslag lagres som referanser, ikke som automatisk bekreftede artsfakta. Et oppslag bør bevare:
- kilde og original URL
- søketekst og hentet navn
- trefftype og eventuell matchscore
- taksonomisk rang/status når kilden tilbyr det
- dato for lagring eller uthenting

Et GBIF-navnetreff mot Catalogue of Life eXtended Release (COL XR) er en taksonomisk navnematching. Det er ikke en visuell identifikasjon og ikke dokumentasjon på at et bestemt individ er riktig artsbestemt. Brukerbekreftelse må være en egen handling og skal aldri utledes av at et oppslag er lagret.

## Proveniens og datakvalitet
Hold tre kategorier atskilt: (1) eksterne kildeopplysninger, (2) egne observasjoner/målinger og (3) brukerbekreftede fakta. Ikke overskriv observasjoner med eksterne data. Bevar kilde, dato og original lenke slik at opplysninger kan etterprøves.

## Anbefalingsprinsipp

Beregninger er signaler for når en plante bør kontrolleres, ikke ordre om å vanne. Vis alltid årsak og datagrunnlag. Ikke gi falsk presisjon fra vilkårlige potte- eller substratfaktorer.

## Første skjema

Alle eksporter skal ha `schemaVersion`, `exportedAt` og en `data`-pakke. Import må validere referanser og versjon før data endres.
