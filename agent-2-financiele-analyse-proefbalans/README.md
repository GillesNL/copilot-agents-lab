# Agent 2 — Eenvoudige financiële analyse op basis van een proef- en saldibalans

## Doel
De agent leest een proef- en saldibalans (Excel/CSV/PDF) en geeft een eerste financiële analyse: kengetallen, opvallende posten en aandachtspunten voor de accountant/controller.

## Scope
- Input: proef- en saldibalans (rekeningnummer, omschrijving, debet-/creditsaldo, eventueel vorig boekjaar).
- Output: kengetallen (liquiditeit, solvabiliteit, rentabiliteit waar mogelijk), signalering van opvallende posten (negatieve saldi op verkeerde kant, grote afwijkingen t.o.v. vorig jaar), en een lijst met vragen voor nader onderzoek.
- De agent **trekt geen definitieve conclusies** over de financiële gezondheid — hij signaleert en onderbouwt, de accountant interpreteert.

## Benodigde kennisbronnen
1. De voorbeeld-proefbalans in `voorbeelddata/`.
2. Optioneel: een rekeningschema met classificatie (vlottend/vast, EV/VV, opbrengsten/kosten) zodat de agent posten goed kan groeperen.
3. Optioneel: benchmarkcijfers van de branche, als deelnemers dat willen toevoegen.

## Bouwstappen in Copilot Studio
1. Agent aanmaken, instructies uit `system-instructions.md` plakken.
2. Voorbeeld-proefbalans toevoegen als kennisbron of los uploaden in de chat.
3. Testen met de scenario's in `testscenarios.md`.
4. Controleren of berekeningen (current ratio, solvabiliteit) kloppen — reken dit zelf na.
5. Instructies aanscherpen als de agent verkeerde totalen gebruikt of posten verkeerd classificeert.

## Let op
- Een proefbalans is vóór correctieboekingen — de agent moet dit als voorbehoud benoemen.
- Kengetallen zijn alleen zinvol met de juiste classificatie (kortlopend vs. langlopend); laat de agent onzekerheid benoemen als classificatie niet eenduidig is.
