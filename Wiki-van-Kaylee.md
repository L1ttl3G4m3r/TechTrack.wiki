# Wiki van Kaylee: TechTrack

Welkom bij de Wiki pagina van Kaylee. Hierin beschrijf ik mijn vooruitgang en iteraties gedurende de 6 weken werkend aan TechTrack. Bij vragen of onduidelijkheden, neem gerust contact op.

---

## Week 1: JavaScript Herhaling & API Introductie

**Doel:** Een solide basis leggen voor JavaScript en API's.

In week 1 lag de focus op het herhalen van essentiële JavaScript-concepten zoals **objecten, arrays, functies en scope.** Om deze concepten te oefenen, heb ik opdrachten uitgewerkt in GitHub in een aparte map: [Oefen Opdrachten](https://github.com/L1ttl3G4m3r/TechTrack/tree/main/TechTrackExercises).

Op woensdag kon ik helaas niet aanwezig zijn vanwege ziekte. Ik heb nagevraagd wat er gedaan was; er bleek een bordspel over code gespeeld te zijn en er ging een brandalarm af, waardoor weinig van de les overbleef.

Donderdag kreeg ik uitleg over API's en het fetchen van data. Ik heb verder onderzoek gedaan om te bepalen welke API geschikt zou zijn voor mijn eindopdracht. Mogelijke keuzes:

| API Naam | Functie | Integratie |
| :-- | :-- | :-- |
| **Spotify** | Alle individuele data over muzieksmaak | OAuth |
| **IMDB** | Informatie over films in bioscopen | API Key |
| **Pokémon TCG** | Alle informatie over Pokémon kaarten (waarde en statistieken) | API Key |

**Keuze:** Pokémon TCG API, vanwege de interessante mogelijkheden voor visualisaties op basis van kaarten en waarde.

---

## Week 2: Concept vaststellen & dataset koppelen

**Doel:** Begin maken met de eindopdracht en data beschikbaar maken.

Tijdens de vakantie ben ik begonnen met het onderzoeken van de dataset. Alle benodigde informatie was beschikbaar via de **Pokémon TCG API** en de **TCGPlayer API**, waardoor ik geen data van meerdere bronnen hoefde samen te voegen.

- Conceptvoorstel gemaakt en ingeleverd: [Conceptvoorstel](https://github.com/L1ttl3G4m3r/TechTrack/blob/main/Pok%C3%A9monTCG/Pok%C3%A9mon%20TCG%20Value%20Explorer%20-%20Kaylee%20Hoek.pdf)
- SvelteKit project opgezet en **D3** geïnstalleerd.
- .env-bestand aangemaakt voor API keys, veilig buiten GitHub gehouden.
- Testvisualisaties opgezet met eigen data:

<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/main/ReadMeImages/week3.png" height="200">

---

## Week 3: D3 opdrachten, CSS en API integratie

**Doel:** Styling optimaliseren, API koppelen en D3 visualisaties werkend krijgen.

### D3 opdrachten

- Uitleg gekregen over verschillende charts in D3.
- Oefeningen uitgevoerd met circles, kleuren en radius op basis van dataset.  

Voorbeelden van mijn vooruitgang:

<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/main/ReadMeImages/joinsOpdracht.png" height="100">
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/main/ReadMeImages/joinsOpdrachtGoed.png" height="100">
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/main/ReadMeImages/joinsOpdrachtCircle.png" height="200">
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/main/ReadMeImages/joinsOpdrachtColor.png" height="200">

---

### CSS optimalisatie & Svelte structuur

- Map- en componentstructuur in **SvelteKit** opgezet voor overzicht.  
- Alle stijlen gecentraliseerd in één global.css.  
- Componenten gestyled zodat ze responsief en consistent zijn. 

**Vooruitgang:**  
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/main/ReadMeImages/werkende%20css.png" alt="CSS overzicht" height="200">

---

### API integratie & dataset koppelen

- Overgestapt van **Pokémon TCG API** naar **Pokemon Price Tracker API** voor actuele marktprijzen.

**Oplossingen:**

- Twee aparte server.js bestanden voor verschillende pagina’s.
- Server-side load functies per pagina.
- Componenten tonen **top 9 duurste Pokémon kaarten** in een 3x3 grid.
- Sorteren op prijs, naam en zeldzaamheid.
- Overlay-functionaliteit met D3 opgezet.

**Vooruitgang:**  
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/main/ReadMeImages/nieuwe%20api.png" alt="Kaarten geladen overzicht" height="200">
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/main/ReadMeImages/nieuwe%20api%20binder.png" alt="Overlay D3 voorbeeld" height="200">

---

## Keuzes & Overwegingen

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

**Doel:** API correct aanspreken in routing en eerste D3 visualisatie maken.

- Feedback gekregen over doelgroep en server-side API structuur.
- Server.js bestanden aangepast, meerdere componenten opgezet met API-aanroepen.

### Feedback

Op maandag bij het laten zien van mijn vooruitgang kreeg ik de vraag voor welke doelgroep ik deze visualisatie ga maken en hier kon ik nog niet een heel goed antwoord op geven. Dat betekend dat ik daar deze week een beter beeld voor mijzelf voor moet maken zodat ik daarna een bij behorende visualisatie kan maken.

Daarnaast werd er ook gezegd dat ik niet perse de +page.server.js bestanden nodig heb om in mijn lib map een algemene server.js file te hebben en hier ben ik dan ook meteen mee aan de slag gegaan. Echter liep ik al snel vast omdat ik via de server side de API probeer te fetchen. Danny gaf mij toen het advies om de API toe te voegen aan componenten i.p.v. de server side pagina's zelf. Hiermee ga ik komende week dan ook verder.

Eerst heb ik hier de server.js aangepast en goed geroute.

<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/main/ReadMeImages/week4_1.png" alt="Code over het verplaatsen van de server.js" height="200">
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/main/ReadMeImages/week4_2.png" alt="Code over het verplaatsen van de server.js" height="200">

Dinsdag hadden wij een les over datum en coördinaten en dat is voor mij niet zo van toepassing dus ik ben verder gegaan aan het kijken of ik de verdere feedback van Danny kan verwerken. Echter heb ik voor mijn gevoel elke manier geprobeerd, maar het blijft altijd vragen om een server side aanspreek punt om zo veilig de data in te kunnen laden. Daarbij heb ik het dan ook opgegeven om alles in server.js te krijgen. Wel heb ik meerdere componenten gemaakt waarin data wordt opgehaald van server.js.

<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/main/ReadMeImages/week4_3.png" height="200">

Woensdag en Vrijdag ben ik de hele tijd bezig geweest met het laten werken van de historische waarde van alle Pokémon kaarten. In de les van vrijdag kwam Danny met een manier hoe ik de routing kan doen met alle bestanden en heb hier de code op aangepast voordat ik verder ging coderen.

<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/main/ReadMeImages/week5_1.png" height="200">

Ik heb daarna nog met Danny gesproken over het niet kunnen ophalen van de geschiedenis van de Pokémon kaarten en die heeft mij een beetje kunnen helpen, maar omdat de documentatie hiervan niet helemaal accuraat was vond ik het moeilijk om op de juiste manier aan te spreken. Eerst dacht ik dat het lag aan de url waarmee ik de API aansprak, maar na het sturen naar de console kwam ik erachter dat hij wel alle data ophielt.

<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/main/ReadMeImages/week5_2.png" height="200">

Toen keek ik bij het opvragen van de juiste code in mijn Clean code javascript bestand en na vaak op 1 manier ophalen niet lukte heb ik het opgelost door per routing te kijken waar het fout ging. Het bleek fout te gaan bij het aanspreken van de "Near Mint" attribute. Doordat ik dit wist heb ik eerst een functie gemaakt die de code ophaalt tot en met deze attribute en daarna heb ik met een andere functie eronder apart de juiste routing aangeslagen. Zo heb ik ook de belangrijke data kunnen ophalen (aangezien ik niet alles nodig had).

<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/main/ReadMeImages/week5_3.png" height="200">

En toen ik eindelijk de juiste data kon ophalen heb ik deze data verwerkt in een mooie D3 visualisatie die ik later nog mooier wil maken, maar ik ben nu al blij dat het werkt aangezien ik hier wel even een tijdje bij stil heb gestaan.

---

## Week 5

**Doel:** Code optimaliseren & testen.

### User test

*   [X] Primaire kleur van kaart in D3 lijnen neerzetten.
*   [X] Visueel beter maken (same width per kaart).
*   [X] Op homepagina een waaier maken van verschillende kaarten i.p.v. 1.
*   [X] USD naar EUR converter.
*   [X] Extra pagina met uitleg over de Pokémon kaarten.
*   [X] I met uileg over Pokémon termen.
*   [ ] Bij D3 een filter optie met "Near Mint" "Damaged" etc. (Ook als je op de lijn klikt dat de rest qua opacity omlaag gaat)
*   [ ] Pagina met specifieke info per Pokémon kaart met versimpelde lijn grafiek.

[User Tests & Code review](https://github.com/L1ttl3G4m3r/TechTrack/blob/main/Pok%C3%A9monTCG/TT202526-Peer%20feedback.pdf)

**Code optimaliseren**

- Semantische verbeteringen, KISS-principe toegepast, meer comments toegevoegd.
- Code review gaf aan dat de structuur duidelijk en logisch is.

**Server live zetten**

- Render gebruikt voor deployment.

**Problemen opgelost door:**

- Mapnaam te wijzigen naar PokemonTCG.
- package-lock.json verplaatst.
- Adapter gewijzigd naar adapter-node.

**Uitlegpagina & interface**

- Uitlegpagina toegevoegd tussen bestaande pagina’s.
- Knop toegevoegd voor navigatie.
- Info-icoon toegevoegd voor extra uitleg over termen.

---

## Week 6

**Doel:** Finish 'n touches

### Code standaarden & wiki bijwerken

Op maandag heb ik wat inschattingen gedaan over de overige user test en ben ik erachter gekomen dat om de laatste interacties toe te voegen dat het best lastig kan worden en hier heb ik niet meer de tijd voor om dit nog toe te voegen. Daarnaast zal het dan ook teveel API calls kosten waardoor ik niet alles meer even goed kan testen en accuraat kan ophalen.

Ik heb er daarom voor gekozen om verder te gaan aan het fine tunen van mijn code en deze in de komende 2 dagen semantischer te maken waardoor de code makkelijker overdraagbaar wordt. Ik lijkt mij belangrijker dan extra functies toevoegen die heel lang gaan duren.

Nadat ik mijn code semantisch heb geschreven ben ik daarna verder gegaan met mijn code standaarden optimaliseren. Zo heb ik een aantal onderwerpen toegevoegd en een aantal gewijzigd zodat dit volledig bij mijn code past.

Als laatste heb ik nog mijn wiki aangepast en heb ik alle bronnen benoemd in hulpmiddelen zodat het voor iedereen duidelijk is waar ik mijn bronnen vandaan heb.

---

## Herkansing

**Doel:** Visualisatie verbeteren.

Na het hebben van het eindgesprek met Danny werd al snel duidelijk dat deze opdracht een goeie uitstraling miste. Zo ben ik daarmee ook aan de slag gegaan om ook dit project met trots op mijn portfolio te kunnen zetten.

Ik heb daarom ook voor mijzelf een takenlijst opgezet met alle benodigde veranderingen aan dit project:

- Achtergrond aanpassen en visueel sterker te maken.
- Buttons aanpassen en een andere kleur geven.
- D3 visualisatie aanpassen door missende onderdelen toe te voegen en te wijzigen.
- Cards beter visualiseren d.m.v. font size en kleur.
- Hoofdscherm anders opstellen zodat er niet overbodig veel naar beneden gescrolled hoeft te worden.
- Eventuele animaties als er tijd is.


**Achtergrond**

Als gauw kwam ik erachter dat de achtergrond veel te sterk was en heel speels eruit ziet. Ik wil eigenlijk een serieuzer beeld gaan creeëren door niet met rood aan de slag te gaan, maar met donkerblauw. Specifiek deze kleur aangezien deze ook wordt gebruikt in de documentatie van de Pokémon Price Tracker en dit mij daarom ook aansprak.

Daarnaast heb ik afscheid genomen van overgebruikte extra achtergronden voor componenten. De gele border was daarbij ook teveel van het goeie en heb ik hierbij weggehaald.


**Buttons**

Als volgende ben ik aan de slag gegaan met het veranderen van de buttons. Deze hadden ook de gele kleur op de hover state en dit past natuurlijk niet meer bij de huidige veranderingen van de achtergrond etc.

Deze buttons heb ik daarnaast ook wat ronder gemaakt en heb ik de over state in lichtblauw gemaakt zodat dit niet zou overlappen met het donkerblauw, maar dat er wel visueel duidelijk is dat je erop kan klikken.

**D3**

Na het gesprek van vrijdag was een van de feedback punten om labels toe te voegen aan de x en y as om zo aan te geven over welke waarde het daadwerkelijk gaat. Dit heb ik dan ook toegevoegd.

Ook was het volgende aandachtspunt om de range van de waarde aan te passen op de content die er is. Voorheen begon ik namelijk op 0, maar om beter in te kunnen zoomen op de verschillen in prijzen heb ik het zo aangepast dat het begint bij de eerste genomen waarde en eindigd bij het einde van de laatste waarde.


**Cards**

Een van de onderdelen die ik zelf heel irritant vond was de fonts en informatie die gedeeld werd onder elke kaart in de binder. Dit heb ik daarom ook aangepast dat de naam iets groter is dan de rest en een andere kleur heeft. Ook heb ik de andere informatie beter geschaald waardoor de informatie wat makkelijker te lezen is.


**Binder Hoofdscherm**

Dan een ander irritatie punt was dat alles onder elkaar stond op een vrij onlogische wijze. Zo heb ik als wijziging aangepast dat je alle knoppen op een rij hebt en daarnaast een tooltip hebt voor extra informatie i.p.v. een drop down menu wat alles naar beneden verschoof.


**Animaties**

Om een beetje een wouw effect te geven heb ik aan het begin van de website een cursor animatie gemaakt dat er een highlight over de cursor heen zit. Dit is simpel om de website te vermooien, maar heeft verder geen andere toegevoegde waarde.

<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/main/ReadMeImages/herkansing1.png" height="200">
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/main/ReadMeImages/herkansing2.png" height="200">
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/main/ReadMeImages/herkansing3.png" height="200">
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/main/ReadMeImages/herkansing4.png" height="200">
<img src="https://github.com/L1ttl3G4m3r/TechTrack/blob/main/ReadMeImages/herkansing5.png" height="200">


---