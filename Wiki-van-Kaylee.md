# Wiki van Kaylee: TechTrack

Welkom bij de Wiki pagina van Kaylee. Hierin beschrijf ik mijn vooruitgangen en iteraties voor de 6 weken werkende aan de TechTrack. Bij vragen of onduidelijkheden, neem gerust contact op.

---

## Week 1: JavaScript Herhaling en API Introductie

**Doel:** Een solide basis leggen voor JavaScript en API's.

In week 1 lag de focus op het herhalen van essentiële JavaScript-concepten. De behandelde onderwerpen omvatten:

* Objecten en Arrays
* Functies en Scope

Om deze concepten te oefenen, heb ik opdrachten uitgewerkt in GitHub. Ik heb een aparte map aangemaakt voor de oefenopdrachten om zo fijn te kunnen werken. Hier is de link naar deze map: [Oefen Opdrachten](https://github.com/L1ttl3G4m3r/TechTrack/tree/main/TechTrackExercises).

Op Woensdag wat ik er niet bij vanwege ziekte, maar ik heb nagevraagd wat we hebben gedaan en hier kwam uit dat er een bordspel is gespeeld over code en dat er een brandalarm af ging waardoor er vrij weinig over bleef van de les.

Donderdag heb ik uitleg gekregen over API's en over het fetchen van API's. Hier heb ik onderzoek naar gedaan welke API ik mogelijk interesant vond om te gaan kiezen en te gaan gebruiken voor mijn eind opdracht. Hier is het volgende uitgekomen.

| API Naam | Functie | Integratie |
| :-- | :-- | :-- |
| **Spotify** | Alle individuele data over jouw muzieksmaak.| 0Auth |
| **IMDB** | Informatie over films die in bioscopen hebben gedraaid. | apiKey |
| **Pokémon ICG** | Alle huidige informatie over Pokémon kaarten zoals waarde en statistieken. | apiKey |

Kijkende naar deze lijst ga ik toch kiezen voor Spotify, omdat hier heel veel informatie te vinden is over muzieksmaak en artiesten.

Nu ga ik nakijken wat mijn hoofdvraag gaat worden om uiteindelijk een visualisatie van te gaan maken.

1. Populariteit & Trends

**Hoofdvraagopties:**
1. Hoe verandert de populariteit van een artiest in de loop van de tijd op Spotify?
2. Welke genres zijn het populairst in 2025 vergeleken met vijf jaar geleden?
3. Hoe verschillen de toptracks per land in termen van energie, dansbaarheid of stemming?

**Mogelijke visualisaties:**
1. Tijdlijn / line chart (populariteit per maand/jaar)
2. Bar chart per genre of land
3. Heatmap van populariteit per land

**Relevante API-data:**
1. artist/{id}/top-tracks
2. audio-features
3. track.popularity
4. charts of playlist endpoints (zoals “Top 50” per land)


2. Artiestanalyse

**Hoofdvraagopties:**
1. Hoe evolueert de muzikale stijl van [artiest] over de jaren heen?
2. Hoe verhoudt de populariteit van samenwerkingen van [artiest] zich tot zijn/haar solo-werk?
3. Wat zijn de meest kenmerkende audiofeatures van [artiest]?

**Mogelijke visualisaties:**
1. Tijdlijn van audiofeatures per album
2. Scatterplot van songs (energie vs. valence, kleur per album)
3. Network graph (samenwerkingen tussen artiesten)

**Relevante API-data:**
artist/{id}/albums
album/{id}/tracks
audio-features
artist-related-artists


3. Tijd & Seizoenseffecten

**Hoofdvraagopties:**
1. Veranderen de kenmerken van populaire nummers door de seizoenen heen (bijv. vrolijkere liedjes in de zomer)?
2. Is er een trend in tempo of energie bij hitnummers door de jaren heen?
3. Zijn er verschillen in de muziek die mensen luisteren op weekdagen versus weekends?

**Mogelijke visualisaties:**
1. Line charts per maand of seizoen
2. Boxplots per tijdsperiode
3. Correlatiegrafieken (bijv. maand ↔ energie)

**Relevante API-data:**
1. user/recently-played (individueel)
2. charts of playlist endpoints per periode
3. audio-features

Na onderzoek te hebben gedaan naar de Spotify web API ben ik erachter gekomen dat het heel moeilijk is om een goeie hoofdvraag te bedenken die echt een goeie visualisatie kunnen bieden. Daarom ga ik nu verder onderzoek doen naar de Pokémon TCG API, omdat dit mijn tweede keuze was en daarnaast ook heel interessant kan zijn met de waarde meenement in de visualisatie.

Hiervan heb ik de volgende API's gevonden die bruikbaar kunnen zijn:

| API Naam | Functie | Integratie | Link |
| :-- | :-- | :-- | :-- |
| **PokeAPI** | Informatie over Pokémon kaarten zelf.| Public | https://pokeapi.co/ |
| **TCG PLayer** | Prijzen en data over huidige assortiment van verkochte Pokémon. | APIKey, Public | https://developer.tcgplayer.com/ |
| **Pokémon TCG** | Alle huidige informatie over Pokémon kaarten zoals waarde en statistieken. | APIKey | https://pokemontcg.io/ |

De gevonden API's geven wat informatie, maar niet heel uitgebreid aangezien het veel gaat over Pokémon kaarten zelf en daar valt weinig in te categoriseren. De categoriën zijn wel benoemd met de Pokémon TCG en TCG Player.

Daarmee word informatie in real time opgehaald en verwerkt. Dit is alleen niet zo met de PokéAPI aangezien die alleen maar statistieken weergeeft van bestaande Pokémon kaarten en deze niet nodig heeft voor actuele data.

De Pokémon TCG heeft een hele uitgebreidde documentatie zie ik na dat je uiteindelijk hebt ingelogd voor een APIkey. Ook kan ik zien dat hier het bestand in json wordt gestuurd en daarmee ook makkelijk kan gebruiken voor mijn project.

Na het vinden van de data is het verstandig om een onderzoeksvraag te komen. Hier heb ik het volgende bedacht:
"Zijn zeldzame kaarten (rarity) altijd meer waard dan gewone kaarten?"

Als laatste had ik de vraag gesteld welke visualisatie ik voor mij zie voor dit onderwerp en hierbij heb ik de volgende ideeën genoteerd:
1. Een Bar chart die huidige prijzen laat zien van sommige Pokémons of überhaupt de prijswaarde in het algemeen laten zien.
2. Ik kan een visueel beeld weergeven van de meest populaire Pokémon kaarten en eventueel Pokémon kaarten op basis van schattigheid (kijkende naar welke Pokémon kaarten populair en als schattig worden aanschouwt).
3. Een visueel beeld van de plekken waar Pokémon kaarten en vaakst beschadigd zijn. (en hoe)
4. Als extra zou ik nog kunnen denken aan een kaartzoeker met filter en sorteer opties, maar dit wil ik later nog gaan uitwerken.

---

## Week 2: Concept duidelijk stellen & dataset koppelen

**Doel:** Een goed begin voor de eindopdracht

In de vakantie ben ik aan de slag gegaan met onderzoek doen naar de dataset die ik heb gekozen. Hier kwam ik al snel achter dat ik alle data kan vinden die ik nodig heb. Daar ben ik heel blij mee, want daardoor hoef ik niet moeilijk te doen en verschillende API's samen proberen te voegen. Hiervan heb ik een conceptvoorstel gemaakt en deze heb ik op maandag ingeleverd op dlo en kan je vinden met de volgende link: [Conceptvoorstel](https://github.com/L1ttl3G4m3r/TechTrack/blob/main/Pok%C3%A9monTCG/Pok%C3%A9mon%20TCG%20Value%20Explorer%20-%20Kaylee%20Hoek.pdf)

Hierbij heb ik dan ook de benodigde aanpassingen gemaakt in mijn wiki om de benoemde onderwerpen goed in een planning neer te zetten.

De volgende les waar ik bij was ben ik aan de slag gegaan met het opzetten van SvelteKit en D3. Dit heb ik in visual code goed geïnstalleerd en in de dev branch aangemaakt. Ook heb ik een .env aangemaakt en goed gekoppeld zodat deze APIKey niet in GitHub komt te staan.

Als opeen volgend heb ik gekeken of ik d3 werkende kon krijgen met eigen ingevulde data. Hier is een foto van de uitslag:
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/dev/ReadMeImages/week3.png" height="200">

---

## Week 3: 

**Doel:** D3 uitwerken

Op maandag is er uitleg gegeven over het maken van verschillende Charts in D3. Hier waren opdrachten van in codepen die ik heb gemaakt om het onder de knie te krijgen.
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/dev/ReadMeImages/joinsOpdracht.png" height="100">

Daarna heb ik mijn best gedaan om het met d3 op te lossen door het kijken naar de voorbeelden in de slides en heb ik de volgende data:
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/dev/ReadMeImages/joinsOpdrachtGoed.png" height="100">
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/dev/ReadMeImages/joinsOpdrachtGoedCode.png" height="200">

Als laatste moest er van elke auto een cirkel komen met een aparte radius.
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/dev/ReadMeImages/joinsOpdrachtCircle.png" height="200">

Dinsdag ben ik aan de slag gegaan met kleuren laten corrensponderen aan de cirkels en daarbij dus aan de data. Ik heb daarvoor Laura haar d3indepth link gebruikt om mijzelf hierover te informeren. dit is het eindresultaat:
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/dev/ReadMeImages/joinsOpdrachtColor.png" height="200">

Ik ben ook verder gegaan aan het verbeteren van mijn project en heb de volgende dingen ondervonden:

### Struggles

**Global CSS koppelen:** De grootste uitdaging deze week was om één centrale CSS (global.css) correct te laten werken voor meerdere Svelte pagina’s (+page.svelte). Het bleek lastig om de stijlen van zowel de homepagina als de binderpagina consistent toe te passen zonder dat component-specifieke stijlen elkaar overschreven.

**Overlay en D3 integratie:** Het opzetten van een overlay voor datavisualisaties met D3 was ingewikkelder dan verwacht, omdat de data eerst geladen moet zijn voordat de chart gerenderd kan worden, en het SVG-element dynamisch moest worden aangestuurd vanuit Svelte.

**Sorteren van kaarten:** Het implementeren van meerdere sorteermogelijkheden (prijs, zeldzaamheid, naam) en ervoor zorgen dat de UI direct reageert op veranderingen was technisch uitdagend. Vooral omgaan met ontbrekende data (bijv. kaarten zonder prijs of zeldzaamheid) gaf complicaties.

### Wat ik hebt geleerd

**Svelte reactive statements:** Ik heb geleerd hoe je reactive statements gebruikt ($:) om de UI automatisch bij te werken wanneer data verandert, bijvoorbeeld voor het renderen van de D3 chart zodra de overlay opent.

**Event handling tussen componenten:** Door het cardsLoaded event van PriceMarket naar de parent te sturen, heb ik inzicht gekregen in hoe dataflow werkt in Svelte.

**CSS centralisatie:** Het samenvoegen van alle stijlen van verschillende pagina’s in één global.css geeft mij een beter overzicht en maakt consistent design makkelijker. Ik heb ook geleerd hoe :global werkt in Svelte om stijlen buiten component scope te laten gelden.

**API werken en data manipulatie:** Het ophalen van kaarten via de Pokémon TCG API en het random selecteren van kaarten heeft mij ervaring gegeven met fetch, API endpoints, paginering en dynamische data in een frontend framework.

### Huidige uitdagingen / waar ik vast loop

**Global CSS koppelen:** Ondanks dat de global.css in de projectstructuur staat en in elke +page.svelte wordt geïmporteerd, lijken sommige stijlen nog niet correct toegepast op alle pagina’s. Vooral de binding van grid-layouts en specifieke overlay styling werkt soms inconsistent. Het blijft onduidelijk of het probleem in de import volgorde, component-specifieke styles of de Svelte compiler ligt.

**Dynamische charts renderen:** De overlay werkt, maar het renderen van de bar chart reageert niet altijd zoals verwacht als de data nog niet volledig geladen is.

**Event-driven updates:** Het sorteren en direct updaten van de binder grid vergt een goede combinatie van reactive statements en event handlers, wat soms leidt tot race conditions bij het laden van data.

---
