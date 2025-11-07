# Coding Standards - Pokémon TCG Project

Dit document beschrijft de coding standards en keuzes die ik hanteer tijdens het ontwikkelen van mijn TechTrack project. Het helpt om consistente, overzichtelijke en onderhoudbare code te schrijven.

---

## 1. Algemene Structuur

- **Project structuur**:

- Elke pagina heeft **eigen +page.server.js** voor server-side data fetching.
- Componenten zoals `Card.svelte` en `PriceMarket.svelte` zijn **herbruikbaar** en worden vanuit `+page.svelte` aangeroepen.

**Voorbeeld component aanroepen in +page.svelte:**
```svelte
<script>
import Card from "$lib/components/Card.svelte";
export let data;
let topCards = data.topCards ?? [];
</script>

{#each topCards as card}
<Card {card} />
{/each}
```

---

## 2. Data Handling & API

- Data wordt altijd **opgevraagd in +page.server.js.**
- Voor elke pagina wordt een **eigen server file** gebruikt om te voorkomen dat data elkaar overschrijft.
- De URL voor de API wordt **exact zo gebruikt als werkt:**
```javascript
const res = await fetch(
  `https://www.pokemonpricetracker.com/api/v2/cards?sortBy=price&sortOrder=desc&limit=9`,
  { headers: { Authorization: `Bearer ${SECRET_API_KEY}` } }
);
```
- Fallbacks:
```javascript
const topCards = (json.data || []).map((c) => ({
  id: c.id || c.tcgPlayerId,
  name: c.name,
  image: c.imageUrl,
  setName: c.setName,
  rarity: c.rarity || 'Onbekend',
  price: Number(c.prices?.market ?? 0)
}));
```

---

## 3. Componenten

- Card.svelte: toont afbeelding, naam, set en prijs van een kaart.
```svelte
<script>
  export let card;
</script>

<div class="card">
  <img src={card.image} alt={card.name} />
  <h3>{card.name}</h3>
  <p>{card.setName} | {card.rarity}</p>
  <p>€{card.price}</p>
</div>
```
- Overlay component (chart) kan **geopend en gesloten worden, staat niet altijd in beeld.
```svelte
<button on:click={() => showOverlay = true}>Open Chart</button>
{#if showOverlay}
  <div class="overlay">
    <button on:click={() => showOverlay = false}>Sluit</button>
    <svg bind:this={svgContainer}></svg>
  </div>
{/if}
```

---

## 4. CSS & Styling

- Alle globale stijlen in **global.css**, component-specifieke stijlen inline in .svelte bestanden.
- Layout:
```css
.binder-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
  margin-top: 2rem;
}
```

---

## 5. Sorteeropties & Interacties

- Sorteeropties: prijs, naam, zeldzaamheid
```svelte
<select bind:value={sortOption} on:change={() => sortCards(sortOption)}>
  <option value="price">Prijs: Hoog → Laag</option>
  <option value="rarity">Zeldzaamheid</option>
  <option value="name">Naam: A → Z</option>
</select>
```
- Sorteerfunctie:
```javascript
function sortCards(option) {
  if (option === "price") {
    displayedCards = [...topCards].sort((a,b) => b.price - a.price);
  } else if (option === "rarity") {
    const order = ["Common","Uncommon","Rare","Rare Holo","Ultra Rare","Secret Rare"];
    displayedCards = [...topCards].sort((a,b) => {
      const aIndex = order.indexOf(a.rarity) ?? 99;
      const bIndex = order.indexOf(b.rarity) ?? 99;
      return aIndex - bIndex;
    });
  } else if (option === "name") {
    displayedCards = [...topCards].sort((a,b) => a.name.localeCompare(b.name));
  }
}
```

---

## 6. Svelte Specifieke Keuze

- **Geen uitgebreide $: reactive statements** overal; enkel waar nodig voor updates.
- Data vanuit server wordt **via export let data** in de pagina gebruikt.
- Event-driven updates waar nodig.

---

## 7. Best Practices

- **Environment variables** gebruiken voor API keys.
- **Caching:** data wordt 1 uur gecachet op server-side.
- **Error handling:** console.error en fallback naar lege array of default waarde.
```javascript
try {
  const res = await fetch(url, { headers });
  if (!res.ok) throw new Error(`API returned ${res.status}`);
} catch(err) {
  console.error("Fout bij ophalen top kaarten:", err);
  return [];
}
```

---

## 8. Toekomstige uitbreiden

- D3 chart overlays uitbreiden met dynamische visualisaties.
- Extra filters of zoekopties later toevoegen.
