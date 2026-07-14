# Copilot Agents Lab

Materiaal voor deelnemers om zelf een Copilot-agent te bouwen (Microsoft 365 Copilot / Copilot Studio, betaalde licentie vereist).

Er zijn drie agents om uit te kiezen. Kies er één, of bouw er meerdere.

| # | Agent | Map |
|---|-------|-----|
| 1 | Facturen inlezen en omzetten naar journaalpost | [`agent-1-facturen-naar-journaalpost/`](./agent-1-facturen-naar-journaalpost) |
| 2 | Eenvoudige financiële analyse op een proef- en saldibalans | [`agent-2-financiele-analyse-proefbalans/`](./agent-2-financiele-analyse-proefbalans) |
| 3 | Beoordelen van een concept-jaarrekening aan de hand van de checklist jaarrekening | [`agent-3-beoordeling-jaarrekening/`](./agent-3-beoordeling-jaarrekening) |

## Structuur per agent

Elke agent-map bevat dezelfde onderdelen:

- **README.md** — doel, scope, in-/output, bouwstappen in Copilot Studio
- **system-instructions.md** — kant-en-klare system prompt / instructies om te plakken in de agent
- **voorbeelddata/** — testbestanden om de agent tegenaan te gooien
- **testscenarios.md** — vragen/inputs om te checken of de agent goed werkt, inclusief verwachte uitkomst

## Algemene bouwstappen (Copilot Studio)

1. Nieuwe agent aanmaken → naam en beschrijving invullen.
2. Instructies plakken uit `system-instructions.md` van de gekozen agent.
3. Kennisbronnen toevoegen (SharePoint-map, geüploade bestanden, of de voorbeelddata uit dit repo).
4. Testen met de scenario's uit `testscenarios.md`.
5. Instructies bijstellen op basis van de output — herhaal tot resultaat klopt.
6. Delen met de groep / publiceren.

## Uitgangspunten

- Alle agents zijn bedoeld als **hulpmiddel**, niet als vervanging van professionele beoordeling. Output altijd laten controleren door een mens.
- Gebruik bij voorkeur **geanonimiseerde of fictieve** klantgegevens in kennisbronnen.
- De voorbeelddata in dit repo is fictief.
