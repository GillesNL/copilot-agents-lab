# Agent 3 — Beoordelen van een concept-jaarrekening aan de hand van de checklist jaarrekening

## Doel
De agent beoordeelt een concept-jaarrekening (Word/PDF) tegen een checklist van verplichte onderdelen en veelvoorkomende aandachtspunten, en levert een bevindingenlijst op.

## Scope
- Input: concept-jaarrekening (balans, resultatenrekening, toelichting, eventueel bestuursverslag) + de checklist.
- Output: puntsgewijze beoordeling per checklistonderdeel — aanwezig / ontbreekt / onduidelijk — met verwijzing naar de vindplaats in het document.
- De agent **geeft geen accountantsoordeel of controleverklaring** — hij ondersteunt de reviewer bij de volledigheidscontrole.

## Benodigde kennisbronnen
1. `checklist/checklist-jaarrekening.md` — basis-checklist (uit te breiden/aan te passen naar het kantoor-format).
2. De concept-jaarrekening die beoordeeld moet worden (door deelnemer zelf aan te leveren of een gefingeerd voorbeeld).

## Bouwstappen in Copilot Studio
1. Agent aanmaken, instructies uit `system-instructions.md` plakken.
2. Checklist toevoegen als kennisbron.
3. Testen met de scenario's in `testscenarios.md` en/of een eigen concept-jaarrekening.
4. Controleren of de agent per checklistpunt een duidelijke, onderbouwde status geeft (niet alleen "ja/nee").
5. Instructies aanscherpen als de agent punten overslaat of te stellige oordelen geeft.

## Let op
- De checklist in dit repo is een **voorbeeld/basis**, geen volledig vervangende norm — pas aan naar het actuele kantoorbeleid en de geldende RJ-richtlijnen/wetgeving (Titel 9 Boek 2 BW).
- De agent moet bij twijfel "onduidelijk / nader te beoordelen" aangeven in plaats van te gokken.
