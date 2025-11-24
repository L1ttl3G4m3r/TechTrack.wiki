# Coding Standards - Pokémon TCG Project

Dit document beschrijft de coding standards en keuzes die ik hanteer tijdens het ontwikkelen van mijn TechTrack project. Het helpt om consistente, overzichtelijke en onderhoudbare code te schrijven.

---

## 1. Algemene Structuur

- **Map structuur**:

```bash
PokemonTCG/
└─ src/
   ├─ components/      # Alle Svelte-componenten
   │  └─ BinderOverlay.svelte
   ├─ routing/         # +page.svelte, +page.server.js
   └─ lib/             # Utilities, helpers
```

**Bestandsnamen**

- Componenten: PascalCase (BinderOverlay.svelte)
- Routing: +page.svelte, +page.server.js
- Grote JS-bestanden: camelCase (dataFetch.js, dataClean.js)
- CSS: global.css
- Afbeeldingen: kleine letters (pokeball.png)

**Code formatting**

- Indentatie: 2 spaties
- Line endings: CRLF
- COmmentaarstijl: inline (//) en blok (/* */) waar nodig

---

## 2. HTML / Svelte templates

**Naming conventies**

- Classes en id's: kebab-case, bij complexe structuren kebab__case
- Voorbeeld

```html
<div class="binder-overlay"></div>
<div class="card__highlighted"></div>
```

**Attributen**

- Quotes: enkel '
- Alt-teksten bij waar nodig
- Gebruik semantische tags waar relevant: <header>, <footer>, <main>, <atricle>

**Structuurvoorbeeld Svelte**

```svelte
<header class="main-header">
  <h1>Pokémon TCG Binder</h1>
</header>
<main>
  <BinderOverlay />
</main>
```

---

## 3. CSS

**Naming conventies**

- Zelfde als HTML/Svelte: kebab-case en kebab__case
- Voorbeeld:

```css
.card__highlighted {
  color: red;
}
```

**Units**

- Globaal: rem en %
- Componenten: px alleen als scaling niet belangrijk is

**Quotes**

- Enkel '

**Properties**

- Properties gegroepeerd met header comments

```css
/* ------------------------- */
/* Reset & body styling */
/* ------------------------- */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: system-ui, sans-serif;
  color: var(--text-color);
}
```

---

## 4. JavaScript

**Naming conventies**

- Variabelen: camelCase
- Functies: benaamde functies

**Functies**

- Gebruik van async functies
- Geen arrow functies
- Voorbeeld:

```javascript
async function fetchData(url) {
  const response = await fetch(url);
  return response.json();
}
```

**Exports**

- Standaard exports voor modules

```javascript
export default fetchData;
```

**Linters**

- ESlint en Prettier zijn aanwezig
- Automatische formatting en linting voor consistente stijl

---

## 5. Svelte / SvelteKit

**Components**

- PascalCase voor componentnamen
- Props: camelCase

**Lifecycle hooks**

- Gebruik waar nodig:

```svelte
<script>
  import { onMount, onDestroy } from 'svelte';

  onMount(() => {
    console.log('Component mounted');
  });

  onDestroy(() => {
    console.log('Component destroyed');
  });
</script>
```

**Event naming**

- Gebruik camelCase

---

## 6. D3

**Selections

- Korte en duidelijke namen

```javascript
const svg = d3.select('svg');
const c = svg.selectAll('circle');
```

**Transitions**

- Niet gebruikt

---

## 7. Vite / Build

**Data hosting**

- Gebruik Render om data online te publiceren

**Development en Build

```bash
npm run dev     # start dev server
npm run build   # build project
```

**Vite configuratie**

- Cofigureer alles via vite.config.js indien nodig
- Gebruik npm scripts voor consistente commands
