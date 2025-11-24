## Inhoudsopgave
1. [Documentatie](#documentatie)
2. [Project Voortgang](#project-voortgang)
3. [List of Requirements](#list-of-requirements)
4. [Overzicht schema API's](#overzicht-schema-api's)
5. [Verdieping Doelgroep](#verdieping-doelgroep)
6. [Hulpmiddelen](#hulpmiddelen)

## Documentatie

### Links naar verschillende platformen die heb gebruikt voor mijn visualisatie en concept
[Pokémon Price Tracker](https://www.pokemonpricetracker.com)


## Project Voortgang


### Hoofdvraag

"Zijn zeldzame Pokémon TCG-kaarten altijd meer waard dan gewone kaarten?"


### Doel van het project
Het doel van dit project is om via interactieve visualisaties inzicht te geven in de relatie tussen de zeldzaamheid van Pokémon TCG-kaarten en hun waarde.

Door de data van de Pokémon TCG Developer API te gebruiken, wil ik onderzoeken of er daadwerkelijk een duidelijke correlatie is tussen rarity en prijs, of dat andere factoren (zoals type, set of populariteit) een rol spelen.


Daarnaast wil ik met het project laten zien dat data op een speelse, interactieve en visueel aantrekkelijke manier gepresenteerd kan worden, passend bij de Pokémon-wereld.


### Algemene planning

*   [X] API-Key toevoegen
*   [X] Testdata ophalen (set, rarity, prijs)
*   [X] Alleen relevante velden selecteren (Data opschonen)
*   [X] Grid layout, hoverflip, filters (Kaartengalerij bouwen)
*   [X] Dynamische weergave met animatie (Linechart ontwikkelen)
*   [X] Sparkles, transitions, pop-ups (Interactie & animatie finetunen)
*   [X] Data interpreteren: klopt alles?
*   [ ] Presentatie voorbereiden (uitleg data)

### Feedback van week 5
*   [X] Primaire kleur van kaart in D3 lijnen neerzetten.
*   [ ] Bij D3 een filter optie met "Near Mint" "Damaged" etc. (Ook als je op de lijn klikt dat de rest qua opacity omlaag gaat)
*   [ ] Pagina met specifieke info per Pokémon kaart met versimpelde lijn grafiek.
*   [X] Op homepagina een waaier maken van verschillende kaarten i.p.v. 1.
*   [X] Visueel beter maken (same width per kaart).
*   [X] USD naar EUR converter.
*   [X] Extra pagina met uitleg over de Pokémon kaarten.

### Als ik tijd over heb
*   [X] Extra filteropties (type, set, generatie)
*   [X] Responsive layout voor mobiel/tablet)

<p align="right"><a href="#inhoudsopgave">Terug naar boven ⬆️</a></p>


## **List of Requirements**

| **List of requirements** | **Methods** |
| :-- | :-- |
| Dynamische dataset | Should have |
| Grote dataset | Should have |
| Dataset met query parameters en filters | Must have |
| Dataset met json format | Must have |
| Dataset die werkt tot het einde | Must have |

## Overzicht Schema API's

| API Naam | Functie | Integratie | Gebruik |
| :-- | :-- | :-- | :-- |
| **Pokemon ICG** | Alle huidige informatie over Pokèmon kaarten zoals waarde en statistieken. | apiKey | Niet meer in gebruik |
| **Pokémon Price Tracker | Betere API, waar ik kan filteren op duurste kaarten | apiKey | In gebruik |

<p align="right"><a href="#inhoudsopgave">Terug naar boven ⬆️</a></p>

## Verdieping Doelgroep

### Wie?

- Liefhebbers van Pokémon: spelers, verzamelaars, nostalgische fans.
- Mensen die kaartmateriaal zien als meer dan een hobby: namelijk als potentieel waarde-object.
- Personen die marktinzicht willen. Niet alleen welke kaart mooi/zleden is, maar ook hoe waarde zich historisch ontwikkelt.

### Wat is de behoefte?

- Inzicht in "waar de waarde zit" binnen Pokémon-kaarten: zeldzaamheid, staat, editie, print, populariteit, meta-waarde.
- Historische contect: Waarom is kaart A aanzienlijk in prijs gestegen? Wat waren de triggers?
- Een tool of framework waarmee ze betere keuzes kunnen maken: welke kaarten zijn "ondergewaardeerd", welke risico op waardedaling, etc.

### Historisch perspectief: evolutie van waarde

- De eerste uitgaven (base set, eerste print) en waarom die nu nog waardevol zijn.
- Deviaties: speciale promo's, alternatieve covers, internationale varianten.
- Uitbraken in populariteit (bijv. door media)
- Risico's: overdrukking, herdrukking, veranderende game-meta of populariteit, opkomst van digitale kaarten.

<p align="right"><a href="#inhoudsopgave">Terug naar boven ⬆️</a></p>

## Hulpmiddelen

De volgende sites heb ik gebruikt om mij te helpen met de juiste informatie verschaffen om mijn code zo te kunnen schrijven:

- [Pokémon Price Tracker API Documentatie](https://www.pokemonpricetracker.com)
- [D3 Documentatie](https://d3js.org/getting-started)
- [SvelteKit Documentatie](https://svelte.dev/docs/kit/introduction)
- [Project online zetten via Render](https://svelte.dev/docs/kit/building-your-app)
- [Geschiedenis kaarten ophalen](https://chatgpt.com/c/69147694-a898-8328-8310-74f6cc960042)
- [Dominante kleur pakken van de kaart](https://chatgpt.com/c/691c86cd-da30-8332-9ab1-c052276b65fa)

<p align="right"><a href="#inhoudsopgave">Terug naar boven ⬆️</a></p>
