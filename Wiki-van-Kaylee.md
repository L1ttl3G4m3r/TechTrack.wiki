# Wiki van Kaylee: TechTrack

Welkom bij de Wiki pagina van Kaylee. Hierin beschrijf ik mijn vooruitgang en iteraties gedurende de 6 weken werkend aan TechTrack. Bij vragen of onduidelijkheden, neem gerust contact op.

---

## Week 1: JavaScript Herhaling en API Introductie

**Doel:** Een solide basis leggen voor JavaScript en API's.

In week 1 lag de focus op het herhalen van essentiële JavaScript-concepten zoals **objecten, arrays, functies en scope**. Om deze concepten te oefenen, heb ik opdrachten uitgewerkt in GitHub in een aparte map: [Oefen Opdrachten](https://github.com/L1ttl3G4m3r/TechTrack/tree/main/TechTrackExercises).

Op woensdag kon ik helaas niet aanwezig zijn vanwege ziekte, maar ik heb nagevraagd wat er was gedaan. Er bleek een bordspel over code te zijn gespeeld en er ging een brandalarm af, waardoor er weinig van de les overbleef.

Donderdag kreeg ik uitleg over API's en het fetchen van API's. Hier ben ik verder onderzoek naar gaan doen om te bepalen welke API geschikt zou zijn voor mijn eindopdracht. Dit leidde tot de volgende mogelijke keuzes:

| API Naam | Functie | Integratie |
| :-- | :-- | :-- |
| **Spotify** | Alle individuele data over jouw muzieksmaak | OAuth |
| **IMDB** | Informatie over films die in bioscopen hebben gedraaid | API Key |
| **Pokémon TCG** | Alle huidige informatie over Pokémon kaarten zoals waarde en statistieken | API Key |

Na afweging heb ik besloten verder te kijken naar de **Pokémon TCG API**, omdat dit een interessant onderwerp biedt voor visualisatie op basis van kaarten en waarde.

---

## Week 2: Concept vaststellen & dataset koppelen

**Doel:** Een goed begin voor de eindopdracht en data beschikbaar maken.

Tijdens de vakantie ben ik begonnen met het onderzoeken van de dataset. Al snel ontdekte ik dat alle benodigde informatie beschikbaar is via de Pokémon TCG API en de TCGPlayer API. Hierdoor hoefde ik geen data van meerdere bronnen samen te voegen. Op basis hiervan heb ik een conceptvoorstel gemaakt en ingeleverd: [Conceptvoorstel](https://github.com/L1ttl3G4m3r/TechTrack/blob/main/Pok%C3%A9monTCG/Pok%C3%A9mon%20TCG%20Value%20Explorer%20-%20Kaylee%20Hoek.pdf).

Daarnaast heb ik SvelteKit opgezet en D3 geïnstalleerd in Visual Studio Code. Ook heb ik een `.env`-bestand aangemaakt voor mijn API key, zodat deze veilig buiten GitHub blijft.

Daarna heb ik getest of D3 werkte met eigen data en hier alvast enkele visualisaties mee opgezet:  

<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/dev/ReadMeImages/week3.png" height="200">

---

## Week 3: D3 opdrachten, CSS en API integratie

**Doel:** Styling optimaliseren, API koppelen en D3 visualisaties werkend krijgen.

### D3 opdrachten

Tijdens deze week heb ik gewerkt aan **D3 visualisaties**:

- Op maandag uitleg gekregen over verschillende charts in D3 en opdrachten uitgevoerd.  
- Oefeningen gedaan met circles, kleuren en radius op basis van dataset.  

Voorbeelden van mijn vooruitgang:

<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/dev/ReadMeImages/joinsOpdracht.png" height="100">
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/dev/ReadMeImages/joinsOpdrachtGoed.png" height="100">
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/dev/ReadMeImages/joinsOpdrachtCircle.png" height="200">
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/dev/ReadMeImages/joinsOpdrachtColor.png" height="200">

---

### Donderdag: CSS optimalisatie en Svelte structuur

Op donderdag heb ik mij volledig gefocust op **CSS**. Ik heb de styling van het hele project van top tot teen gefixt en ervoor gezorgd dat alles netjes staat op elke pagina. Hierbij heb ik:

- De map- en componentstructuur in **SvelteKit** opgezet zodat alles logisch en overzichtelijk staat.  
- Alle stijlen **gecentraliseerd** in één global.css, inclusief grids en flex-layouts.  
- Componenten zo gestyled dat ze **responsief** en consistent op elke pagina worden weergegeven.  

**Vooruitgang:**  
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/dev/ReadMeImages/werkende%20css.png" alt="CSS overzicht" height="200">

---

### Vrijdag: API integratie en dataset koppelen

Op vrijdag ben ik bezig geweest met **het koppelen van de API**. Aanvankelijk gebruikte ik de Pokémon TCG API, maar deze werkte niet optimaal en was beperkt in interactie. Daarom ben ik overgestapt naar de **Pokemon Price Tracker API**, die actuele marktprijzen en interactieve data levert.

#### Struggles:

- Eerst probeerde ik **alle API-aanroepen in één server.js** te doen, maar dit leidde tot conflicten en overschreven data.  
- Uiteindelijk heb ik **twee aparte server.js bestanden aangemaakt** (één voor elke pagina), zodat elk onderdeel van de applicatie zijn eigen data betrouwbaar kan ophalen.  
- Ik moest de code volledig herschrijven zodat deze **compatibel is met de nieuwe dataset**, inclusief marktprijzen, zeldzaamheid en set-namen.  
- Ik heb de documentatie grondig bestudeerd om te begrijpen hoe ik de API correct kan aanspreken.  

#### Resultaten:

- Elke pagina heeft nu een **eigen server-side load function**, waardoor data betrouwbaar wordt geladen.  
- Componenten tonen **de top 9 duurste Pokémon kaarten in een 3x3 grid**, met naam, set en marktprijs.  
- Sorteren op prijs, naam en zeldzaamheid werkt correct.  
- Overlay-functionaliteit met D3 is opgezet en klaar voor verdere visualisaties.

**Vooruitgang:**  
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/dev/ReadMeImages/nieuwe%20api.png" alt="Kaarten geladen overzicht" height="200">
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/dev/ReadMeImages/nieuwe%20api%20binder.png" alt="Overlay D3 voorbeeld" height="200">

---

## Keuzes en Overwegingen

Tijdens deze week heb ik verschillende **bewuste keuzes** gemaakt in de opzet van mijn project. Hieronder een overzicht:

### 1. Timer verwijderen
Aanvankelijk had ik een timer toegevoegd die de resterende tijd tot nieuwe data zou weergeven.  
**Keuze:** Ik heb besloten deze te verwijderen omdat ik dit **onnodig vond** voor de functionaliteit van mijn project. De kaarten worden sowieso in real-time geladen via de server-side functies, dus een timer voegde weinig waarde toe.

### 2. URL API-aanroep
Tijdens het werken met de Pokémon Price Tracker API kwam ik erachter dat **geen enkele andere manier werkte** om de API correct aan te spreken.  
**Keuze:** Ik heb ervoor gekozen om de API aan te spreken via de URL:  

```javascript
const res = await fetch(
    `https://www.pokemonpricetracker.com/api/v2/cards?sortBy=price&sortOrder=desc&limit=9`,
    {
        headers: { Authorization: `Bearer ${SECRET_API_KEY}` }
    }
);
```

### 3. Overlay functionaliteit
- De datavisualisatie (D3 chart) wordt **niet standaard weergegeven**, maar kan geopend en gesloten worden door de gebruiker.
- Hierdoor blijft de pagina overzichtelijk en kan de gebruiker zelf kiezen wanneer de chart zichtbaar is.
- Openen via de 📊-knop en sluiten via de terugknop in de overlay.

### 4. Gebruik van reactive statements
- Ik heb ervoor gekozen om de code te schrijven zonder veel `$:` reactive statements.
- Reden: ik ben hier nog niet genoeg mee bekend om dit veilig overal toe te passen.
- Sorteren en rendering van de overlay gebeuren via expliciete functies en event-handling.

### 5. Server-side data en caching
- Data wordt opgehaald in `binder/+page.server.js` en gecached voor 1 uur.
- Conclusie: voorkomt overmatig API-verkeer en houdt de pagina responsief.

### 6. Sorteren van kaarten
- Kaarten kunnen client-side worden gesorteerd op:
- Prijs (hoog → laag)
- Naam (A → Z)
- Zeldzaamheid
- Dit gebeurt volledig op basis van de `displayedCards` array.

### 7. Gebruik van marktprijzen
- De originele `price` property van de API gaf vaak `0` terug.
- Ik heb gekozen om de actuele marktprijs (`prices.market`) te gebruiken.
- Conclusie: toont altijd een realistische waarde voor de kaarten.

### 8. Componentstructuur
- Alle logica staat nu in **+page.svelte**, zodat Card en PriceMarket alleen verantwoordelijk zijn voor rendering.
- Conclusie: eenvoudiger te debuggen en overzichtelijk voor toekomstige uitbreidingen.

---

## Week 4

**Doel:** API op de juiste manier aanspreken in mijn routing en eerste d3 visualisatie maken.

### Feedback

Op maandag bij het laten zien van mijn vooruitgang kreeg ik de vraag voor welke doelgroep ik deze visualisatie ga maken en hier kon ik nog niet een heel goed antwoord op geven. Dat betekend dat ik daar deze week een beter beeld voor mijzelf voor moet maken zodat ik daarna een bij behorende visualisatie kan maken.

Daarnaast werd er ook gezegd dat ik niet perse de +page.server.js bestanden nodig heb om in mijn lib map een algemene server.js file te hebben en hier ben ik dan ook meteen mee aan de slag gegaan. Echter liep ik al snel vast omdat ik via de server side de API probeer te fetchen. Danny gaf mij toen het advies om de API toe te voegen aan componenten i.p.v. de server side pagina's zelf. Hiermee ga ik komende week dan ook verder.

Eerst heb ik hier de server.js aangepast en goed geroute.

<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/dev/ReadMeImages/week4_1.png" alt="Code over het verplaatsen van de server.js" height="200">
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/dev/ReadMeImages/week4_2.png" alt="Code over het verplaatsen van de server.js" height="200">

Dinsdag hadden wij een les over datum en coördinaten en dat is voor mij niet zo van toepassing dus ik ben verder gegaan aan het kijken of ik de verdere feedback van Danny kan verwerken. Echter heb ik voor mijn gevoel elke manier geprobeerd, maar het blijft altijd vragen om een server side aanspreek punt om zo veilig de data in te kunnen laden. Daarbij heb ik het dan ook opgegeven om alles in server.js te krijgen. Wel heb ik meerdere componenten gemaakt waarin data wordt opgehaald van server.js.

<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/dev/ReadMeImages/week4_3.png" height="200">

Woensdag en Vrijdag ben ik de hele tijd bezig geweest met het laten werken van de historische waarde van alle Pokémon kaarten. In de les van vrijdag kwam Danny met een manier hoe ik de routing kan doen met alle bestanden en heb hier de code op aangepast voordat ik verder ging coderen.

<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/dev/ReadMeImages/week5_1.png" height="200">

Ik heb daarna nog met Danny gesproken over het niet kunnen ophalen van de geschiedenis van de Pokémon kaarten en die heeft mij een beetje kunnen helpen, maar omdat de documentatie hiervan niet helemaal accuraat was vond ik het moeilijk om op de juiste manier aan te spreken. Eerst dacht ik dat het lag aan de url waarmee ik de API aansprak, maar na het sturen naar de console kwam ik erachter dat hij wel alle data ophielt.

<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/dev/ReadMeImages/week5_2.png" height="200">

Toen keek ik bij het opvragen van de juiste code in mijn Clean code javascript bestand en na vaak op 1 manier ophalen niet lukte heb ik het opgelost door per routing te kijken waar het fout ging. Het bleek fout te gaan bij het aanspreken van de "Near Mint" attribute. Doordat ik dit wist heb ik eerst een functie gemaakt die de code ophaalt tot en met deze attribute en daarna heb ik met een andere functie eronder apart de juiste routing aangeslagen. Zo heb ik ook de belangrijke data kunnen ophalen (aangezien ik niet alles nodig had).

<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/dev/ReadMeImages/week5_3.png" height="200">

En toen ik eindelijk de juiste data kon ophalen heb ik deze data verwerkt in een mooie D3 visualisatie die ik later nog mooier wil maken, maar ik ben nu al blij dat het werkt aangezien ik hier wel even een tijdje bij stil heb gestaan.

---

## Week 5

**Doel:** De code optimaliseren en testen.

### User test

Op maandag zijn er 2 user tests gedaan om te kijken wat er nog ontbreekt of niet gesnapt wordt aan de browser. Hier kwamen veel ondervindingen uit en dat heb ik als extra doelen toevoegd op de hoofdpagina:

*   [X] Primaire kleur van kaart in D3 lijnen neerzetten.
*   [X] Visueel beter maken (same width per kaart).
*   [X] Op homepagina een waaier maken van verschillende kaarten i.p.v. 1.
*   [X] USD naar EUR converter.
*   [X] Extra pagina met uitleg over de Pokémon kaarten.
*   [X] I met uileg over Pokémon termen.
*   [ ] Bij D3 een filter optie met "Near Mint" "Damaged" etc. (Ook als je op de lijn klikt dat de rest qua opacity omlaag gaat)
*   [ ] Pagina met specifieke info per Pokémon kaart met versimpelde lijn grafiek.

Deze doelen wil ik kijken in hoeverre ik kan komen en als dit mij niet lukt ik dit dan ook zeker aangeef als wat ik had gedaan als ik meer tijd had gehad.

Ook heb ik een formulier moeten invullen die ik op woensdag heb af gemaakt aangezien ik toen ook de code review heb gedaan. Dit is het ingevulde bestand:

[User Tests & Code review](https://github.com/L1ttl3G4m3r/TechTrack/blob/dev/Pok%C3%A9monTCG/TT202526-Peer%20feedback.pdf)

### Code optimalisatie

Op dinsdag heb ik me gericht op het semantisch verbeteren van mijn code. Hierbij heb ik vooral de KISS-methode toegepast. Ook heb ik meer comments toegevoegd, zodat de code beter overdraagbaar is.

Tijdens de code review op woensdag kreeg ik terug dat mijn code duidelijk en logisch is opgebouwd. Wel gebruik ik soms termen die voor sommige klasgenoten minder bekend zijn. Dat wil ik aan het einde van het project oppakken, zodat ik in één keer consistent taalgebruik kan doorvoeren en meteen kan controleren of de code na de aanpassingen nog naar behoren werkt.

### Server live zetten

Op vrijdag ben ik met Danny aan de slag gegaan met het live zetten van mijn server via Render. Ik koos Render omdat mijn portfolio daar ook al op staat, wat het beheer eenvoudiger maakt.

Het deployen ging niet in één keer goed. Mijn project stond in een diper mapniveau (/PokemonTCG/PokemonTCG), waardoor Render deze structuur niet goed herkende. Uiteindelijk heb ik dit opgelost door:

* De mapnaam te wijzigen van PokémonTCG naar PokemonTCG
* De package-lock.json te verplaatsen naar de juiste map
* Over te stappen van adapter-auto naar adapter-node, omdat Render een specifieke adapter nodig had

Na meerdere foutmeldingen en wat troubleshooting is het uiteindelijk gelukt om de server live te krijgen.

### Uitlegpagina en interface-verbeteringen

Op dezelfde dag heb ik een uitlegpagina toegevoegd die tussen de bestaande pagina’s staat. Deze pagina verduidelijkt voor wie de browser bedoeld is en waarom je deze zou gebruiken. Omdat het een statische pagina is, was het niet nodig om een +page.server.js toe te voegen. Ik heb een eenvoudige knop toegevoegd om door te gaan naar de volgende pagina.

Tot slot heb ik op vrijdag een informatie-icoontje (i) toegevoegd. Dit icoon opent een dropdown met uitleg over verschillende Pokémontermen. Ik heb dit geplaatst tussen de statische tekst en de binder met filters en statistieken, zodat de gebruiker snel extra informatie kan vinden wanneer dat nodig is.

---

## Week 6

**Doel:** Finish 'n touches

### Code standaarden & wiki bijwerken

Op maandag heb ik wat inschattingen gedaan over de overige user test en ben ik erachter gekomen dat om de laatste interacties toe te voegen dat het best lastig kan worden en hier heb ik niet meer de tijd voor om dit nog toe te voegen. Daarnaast zal het dan ook teveel API calls kosten waardoor ik niet alles meer even goed kan testen en accuraat kan ophalen.

Ik heb er daarom voor gekozen om verder te gaan aan het fine tunen van mijn code en deze in de komende 2 dagen semantischer te maken waardoor de code makkelijker overdraagbaar wordt. Ik lijkt mij belangrijker dan extra functies toevoegen die heel lang gaan duren.

Nadat ik mijn code semantisch heb geschreven ben ik daarna verder gegaan met mijn code standaarden optimaliseren. Zo heb ik een aantal onderwerpen toegevoegd en een aantal gewijzigd zodat dit volledig bij mijn code past.

Als laatste heb ik nog mijn wiki aangepast en heb ik alle bronnen benoemd in hulpmiddelen zodat het voor iedereen duidelijk is waar ik mijn bronnen vandaan heb.

---