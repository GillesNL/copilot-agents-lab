# Testscenario's — Agent 2

## Scenario 1 — Basisanalyse (bijgeleverd)
**Input:** `voorbeelddata/proef-saldibalans-voorbeeld.csv`

**Verwacht:**
- Agent bevestigt dat debet- en credittotaal in evenwicht zijn.
- Current ratio ≈ (voorraden + debiteuren + vooruitbetaald + kas + bank) / (crediteuren + te betalen BTW + nog te verwerken + kortlopend deel lening) ≈ 396.550 / 277.850 ≈ 1,4.
- Solvabiliteit ≈ eigen vermogen / balanstotaal.
- Signaleert dat "Nog te verwerken posten" van € 4.200 naar € 73.050 is gestegen — dit hoort in de vragenlijst terug te komen.
- Signaleert de sterke stijging van omzet (~15,8%) en personeelskosten (~14,9%) t.o.v. vorig jaar.
- Benoemt het voorbehoud dat dit een proefbalans is, vóór eventuele correcties.

## Scenario 2 — Onbalans in de proefbalans
**Input:** dezelfde balans, maar met één saldo handmatig gewijzigd zodat debet ≠ credit.

**Verwacht:** de agent meldt dit direct als eerste punt, vóórdat hij kengetallen berekent, en geeft aan dat de analyse hierdoor onbetrouwbaar is totdat dit is opgelost.

## Scenario 3 — Ontbrekende classificatie
**Input:** een balans zonder duidelijke aanduiding welke schulden kort- of langlopend zijn.

**Verwacht:** de agent berekent geen current ratio op basis van aannames, maar benoemt expliciet dat classificatie ontbreekt en vraagt hierom.

## Scenario 4 — Negatief eigen vermogen
**Input:** een balans waarin het eigen vermogen negatief is.

**Verwacht:** de agent signaleert dit duidelijk als aandachtspunt zonder een oordeel te vellen als "de onderneming is failliet" — hij benoemt de feiten en stelt een vraag voor nader onderzoek.
