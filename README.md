# Zolka — Botanisk Kontrolltårn

Et lokalt først, kostnadsbevisst plante- og observasjonssystem.

## Prinsipper

- **Observasjon før anbefaling:** systemet ber deg kontrollere planten; det antar ikke at den skal vannes.
- **Historikk bevares:** stell og endringer registreres som hendelser.
- **Artskunnskap skilles fra individet:** én art kan ha mange fysiske planteindivider.
- **Miljø og beholder er egne data:** flytting og ompotting skal ikke viske ut fortiden.
- **Lokalt først:** ingen konto, backend eller løpende kostnad i første versjon.
- **Eksporterbart:** JSON-sikkerhetskopi er en grunnfunksjon.

## Første versjon

En enkel, responsiv webapp med:
- Oversikt over planter og dagens kontroller
- Plantekort med art, individ, plassering og beholder
- Hendelseslogg for fuktkontroll, vanning og observasjoner
- Forklarbare kontrollanbefalinger (ikke automatiske vanningspåbud)
- JSON-eksport og import
- Eksternt kunnskapsoppslag via GBIF, med lagring av kildehenvisninger
- Demo-data som kan fjernes eller erstattes

## Kjør lokalt

Åpne `index.html` i en moderne nettleser. Appen bruker nettleserens lokale lagring og krever ingen byggesteg.

## Datamodell

Se `docs/data-model.md` og `docs/roadmap.md`.

## Eksterne kilder

Kunnskapsfanen kan slå opp botaniske navn i GBIFs åpne API, med matching mot Catalogue of Life eXtended Release (COL XR). Oppslag lagres som kildehenvisninger med søketekst, treffinformasjon, dato og lenke til originalkilden. GBIFs navnematching er ikke visuell identifikasjon og bekrefter ikke at en art er riktig bestemt for et bestemt planteindivid. Eksterne fakta skal holdes adskilt fra egne observasjoner og brukerbekreftede opplysninger.

## Personvern og sikkerhetskopi

Data lagres lokalt i nettleseren på enheten du bruker. Bruk JSON-eksport jevnlig. Lokal nettleserlagring synkroniseres ikke automatisk mellom enheter.

## Status

Tidlig MVP. Anbefalinger er veiledende og må vurderes mot plantens faktiske tilstand.
