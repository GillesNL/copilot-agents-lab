# Agent 1 — Facturen inlezen en omzetten naar journaalpost

## Doel
De agent leest een (inkomende) factuur — PDF, foto of gescand document — en zet deze om in een voorstel voor een journaalpost, inclusief grootboekrekening, BTW-verwerking en toelichting.

## Scope
- Input: één factuur per keer (PDF/afbeelding), of een korte omschrijving van de factuurregels.
- Output: journaalpost-voorstel (debet/credit, bedragen, BTW-code) + korte motivatie + eventuele twijfelpunten.
- De agent **boekt niets automatisch** — het blijft een voorstel dat een mens controleert en invoert.

## Benodigde kennisbronnen
1. Een **grootboekschema** (rekeningnummers + omschrijvingen) van de (fictieve) organisatie — voeg dit toe als kennisbron of laat deelnemers er zelf één maken.
2. Eventueel: BTW-tabel (0%, 9%, 21%, verlegd, intracommunautair).
3. De voorbeeldfactuur in `voorbeelddata/` om te testen.

## Bouwstappen in Copilot Studio
1. Maak de agent aan, plak de instructies uit `system-instructions.md`.
2. Voeg je grootboekschema toe als kennisbron (Word/Excel/PDF).
3. Test met de voorbeeldfactuur in `voorbeelddata/factuur-connectnl.pdf`.
4. Controleer of de agent:
   - alle bedragen en het BTW-percentage correct overneemt;
   - een logische grootboekrekening kiest (en aangeeft als hij twijfelt);
   - het journaalpost-voorstel in een vast, leesbaar format presenteert.
5. Verfijn de instructies als de agent verkeerde rekeningen kiest of bedragen mist.

## Let op
- Agent mag nooit bedragen "verzinnen" als deze niet leesbaar zijn — dan moet hij dat expliciet melden.
- BTW-berekening altijd laten narekenen (subtotaal × percentage = BTW-bedrag, en dit laten kloppen met totaal).
