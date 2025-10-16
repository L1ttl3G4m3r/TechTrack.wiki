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
| **Pokemon ICG** | Alle huidige informatie over Pokèmon kaarten zoals waarde en statistieken. | apiKey |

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

2. Audio-eigenschappen & Muziekstijlen
**Hoofdvraagopties:**
1. Hoe verschillen de muzikale eigenschappen (zoals tempo, energie en valence) tussen genres?
2. Wat zijn de typische audio-eigenschappen van de populairste liedjes van [jaar]?
3. Hoe onderscheidt de muziek van [artiest] zich qua audiofeatures van die van vergelijkbare artiesten?

**Mogelijke visualisaties:**
1. Scatterplot (energie vs. dansbaarheid)
2. Radar chart (gemiddelde audiofeatures per genre)
3. Boxplot (distributie van valence/tempo per artiest of genre)

**Relevante API-data:**
audio-features endpoint
artist → genres
track → popularity

3. Regionale & Culturele Vergelijkingen
**Hoofdvraagopties:**
1. Welke verschillen zijn er tussen de populairste genres in verschillende landen?
2. Hoe varieert de gemiddelde “dansbaarheid” van muziek tussen regio’s?
3. Zijn er overeenkomsten in muziekvoorkeuren tussen buurlanden?

**Mogelijke visualisaties:**
1. Wereldkaart of choropleth (kleur op basis van metric zoals energie)
2. Clusterdiagram (landen met vergelijkbare muzieksmaken)
3. Bar charts per regio

**Relevante API-data:**
1. playlist/{country_code}/top-tracks
2. audio-features
3. track.popularity

4. Artiestanalyse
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

5. Tijd & Seizoenseffecten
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

---