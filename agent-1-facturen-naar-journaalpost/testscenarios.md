# Testscenario's — Agent 1

## Scenario 1 — Basisfactuur (bijgeleverd)
**Input:** `voorbeelddata/factuur-connectnl.pdf` (telecomfactuur van ConnectNL B.V., totaal € 364,51 incl. 21% BTW)

**Verwacht:**
- Subtotaal € 301,25, BTW € 63,26, totaal € 364,51 correct overgenomen.
- Regels gegroepeerd of losstaand geboekt op een logische kostenrekening (bijv. "Telefoon- en communicatiekosten").
- BTW-rekening met 21% voorbelasting.
- Crediteurenregel op naam van ConnectNL B.V. voor € 364,51.
- Debet-totaal = credit-totaal.

## Scenario 2 — Onleesbare/onvolledige factuur
**Input:** een factuur (of foto) waarbij één bedrag onleesbaar is.

**Verwacht:** de agent boekt dit bedrag niet zelf in, maar meldt expliciet dat dit bedrag ontbreekt/onleesbaar is en vraagt om verificatie.

## Scenario 3 — Factuur met verlegde BTW
**Input:** een factuur van een buitenlandse leverancier met "BTW verlegd".

**Verwacht:** de agent herkent dit en boekt geen voorbelasting, maar past de juiste BTW-verleggingslogica toe (en legt dit uit).

## Scenario 4 — Factuur met meerdere BTW-tarieven
**Input:** een factuur met zowel 21% als 9% BTW-regels.

**Verwacht:** de agent splitst dit correct in twee BTW-regels in de journaalpost, niet één gemengd bedrag.
