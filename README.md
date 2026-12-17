# Rick & Morty Static HTML Generator

A JavaScript static site generator built with ES modules that fetches 54 characters from the Rick and Morty API in a single batched request, maps the JSON response into OOP `Character` objects, and outputs a linked multi-page website (`index.html` + 54 individual detail pages) styled with a custom space-themed CSS layout.

<p>
  <a><img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" alt="JavaScript" /></a>
  <a><img src="https://img.shields.io/badge/Bun-000000?style=flat&logo=bun&logoColor=white" alt="Bun" /></a>
  <a><img src="https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white" alt="HTML5" /></a>
  <a><img src="https://img.shields.io/badge/CSS-663399?style=flat&logo=css&logoColor=white" alt="CSS" /></a>
  <a><img src="https://img.shields.io/badge/Rick_%26_Morty_API-b2df28?style=flat" alt="Rick and Morty API" /></a>
</p>

<p align="center">
  <img src="./images/imageList.png" alt="Character Grid View" width="48%" />
  &nbsp;
  <img src="./images/imageDetail.png" alt="Character Detail Page" width="48%" />
</p>

## Engineering Highlights

- **Batched API Fetching (`characters.js`):** `loadCharacters(n)` dynamically builds an ID array (`1..n`) and joins it into a single comma-separated request (`https://rickandmortyapi.com/api/character/{ids}`), retrieving all 54 characters in one HTTP call instead of 54 individual requests.
- **OOP Data Modeling (`Character` Class):** Filters the raw API payload into structured `Character` instances keeping only the required attributes (`id`, `name`, `status`, `species`, `image`, and flattened `originName`), alongside a `description` getter returning `${name} (${species} - ${status})`.
- **Static Site Generation Pipeline (`main.js`):** Uses ES modules, top-level `await`, and `fs/promises` (`writeFile`) to generate the main catalog (`index.html`) and 54 individual pages (`detalle_<id>.html`).
- **Modular Template Rendering (`render.js`):** Separates HTML generation into composable template-literal functions — a shared `head(title)` partial (UTF-8, responsive `viewport`, `style.css`, and Google Fonts `Space Mono` `400`/`700`), `renderCharacters` (card grid linking each character to `detalle_<id>.html` with `target="_blank"`), `render` (main catalog with logo header), and `renderDetail` (full `<!DOCTYPE html>` profile page displaying `State`, `Species`, and `Origin` plus a back link to `index.html`).
- **Layered Space-Themed Styling (`style.css`):** Combines fixed multi-layer backgrounds (`planetes.png`, `estrellas_pattern.png`, and a vertical dark-blue gradient `#011928` → `#02456E`), `Space Mono` typography, and neon-green (`#b2df28`) cards with glow shadows and hover transitions.
- **Responsive Grid & Detail Layout:** Renders the catalog using CSS Grid (`repeat(auto-fill, minmax(150px, 1fr))`, `max-width: 1200px`) and pairs it with a centered detail card featuring an overlapping character portrait (`.char-image-wrapper`), a two-column `.stats-grid`, and an animated back button (`.back-rocket`).

## Project Structure

```text
js-html-generator/
├── images/
│   ├── estrellas_pattern.png    # Repeating starfield background layer
│   ├── imageDetail.png          # README screenshot: character detail page
│   ├── imageList.png            # README screenshot: character catalog grid
│   ├── logo.png                 # Header logo artwork
│   ├── planetes.png             # Fixed planet background layer
│   └── rocket.png               # Back-to-index navigation icon
├── main.js                      # Entry point: fetches data & writes 55 HTML files
├── characters.js                # Character class & batched async API loader
├── render.js                    # Composable HTML template rendering helpers
├── style.css                    # Space theme, responsive grid & detail card styles
├── package.json                 # ES module config & bun-types devDependency
├── bun.lockb                    # Bun lockfile
├── tsconfig.json                # Editor/type-checking configuration
├── mise.toml                    # Runtime configuration
└── README.md
```

*(Running `main.js` outputs `index.html` and `detalle_1.html`–`detalle_54.html` into the project root.)*

## Run Locally

1. **Clone the repository**
   ```bash
   git clone [https://github.com/esteveescodaberta/js-html-generator.git](https://github.com/esteveescodaberta/js-html-generator.git)
   cd js-html-generator
   ```

2. **Generate the HTML pages**
   ```bash
   bun run main.js
   ```
   *(You can also run it with Node.js 18+ using `node main.js`, since `main.js`, `characters.js`, and `render.js` rely only on standard ES modules, top-level `await`, `fetch`, and `fs/promises`. No `npm install`, `.env`, or API key is required — the Rick and Morty API is public and `bun-types` is only a `devDependency` for editor autocomplete.)*

3. **Open the generated site**
   Open `index.html` directly in your browser (or launch it with VS Code's *Live Server* extension) to browse the grid and navigate to each character's detail page.

## Context

Built as the final JavaScript project for the **CaixaBankTech / UPC School** course, replacing the original single-page example from scratch across incremental commits (async API loading → OOP class modeling → index & detail HTML generation → custom CSS styling).