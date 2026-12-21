# ADR-01 – Privremeno zaključavanje mesta u centralnoj bazi

## Status
Prihvaćeno

## Datum
21.12.2026.

## Kontekst
Onlajn kupovina i prodaja na blagajni koriste ista mesta za
određjenu projekciju. Tokom plaćanja vidiš opciju da
dva kupca mogu pokušati kupiti isto mesto. To može uzrokovati problem
duple prodaje.

## Odluka
Kada idete na plaćanje, izabrana mesta se na kratko zadrže.
zaključavaju u centralnoj bazi podataka na 10 minuta.
Zaključavanje svih izabranih mesta izvršava se u jednoj
operaciji.

Tokom tog perioda mesta nisu dostupna drugim kupcima ni
operaterima na blagajni. Nakon uspešnog plaćanja mesta dobijaju
status prodatih, a ako plaćanje ne prođje ili
istekne vreme, ona se automatski oslobađaju.

## Razmatrane alternative

- **Provera dostupnosti nakon plaćanja** – postoji mogućnost
  da kupac plati mesto koje je već prodato.
- **Odvojene evidencije za blagajnu i onlajn prodaju** –
  povećavaju rizik od neusaglašenosti podataka i duple prodaje.
- **Zaključavanje bez vremenskog ograničenja** – mesta mogu
  ostati nedostupna ukoliko kupac odustane od kupovine.

## Posledice

Prednosti:
- Sprečavanje duple prodaje istog mesta.
- Jedinstvena evidencija dostupnih mesta.
- Usklađenost onlajn prodaje i prodaje na blagajni.

Nedostaci:
- Zavisnost od dostupnosti centralne baze podataka.
- Potreba za automatskim oslobađanjem zaključanih mesta.

## Povezani zahtevi

- FR-04 – Privremeno zaključavanje mesta tokom plaćanja.
- FR-05 – Oslobađanje mesta nakon neuspešnog ili prekinutog plaćanja.
- NFR-03 – Pouzdanost evidencije i konkurentnost prodaje.

## Povezani dijagrami

- Dijagram stanja
- Dijagram sekvence
- Dijagram aktivnosti
