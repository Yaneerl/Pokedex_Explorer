![Pokédex Explorer banner with an abstract catalog and stat visualization](docs/readme-banner.svg)

# Pokédex Explorer

An interactive web application for discovering Pokémon, exploring their details, saving favorites, and comparing base stats. It uses data from [PokéAPI](https://pokeapi.co/) and a responsive interface inspired by the Pokédex device.

## Key Features

- **Catalog (/):** Search by partial name or number; filter by type, generation, and classification; sort results, reset filters, and browse up to 20 Pokémon per page.
- **Pokémon Details (/pokemon/:id):** View artwork, types, English descriptions, six base stats, abilities, height, and weight.
- **Evolution Chains:** Explore complete evolution chains, including branching paths, with links to each Pokémon's details.
- **Normal, Shiny, and Mega Forms:** Switch between available forms, with artwork and data updated accordingly and fallbacks for missing images.
- **Favorites (/favorites):** Add or remove Pokémon using the heart button. Favorites persist in `localStorage` after refreshing; forms of the same species share one favorite.
- **Comparison (/compare):** Select Pokémon from search results or favorites, including Mega forms, and compare stats, differences, totals, advantages, and ties. The comparison is based on base stats only; it does not predict battle outcomes.
- **Pokémon of the Day:** Discover a daily Pokémon, saved in the browser according to the local date.

The interface includes mobile-friendly layouts, loading, error, and empty states, skeleton loading on the details page, and reduced-motion support. Search, filters, and pagination are preserved when returning to the catalog without a full page reload.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| React | Component-based user interface |
| TypeScript | Type safety |
| Vite | Development server and production build |
| React Router | Client-side navigation |
| CSS | Custom responsive styling |
| PokéAPI | Pokémon data, fetched using the native Fetch API |
| Vitest, React Testing Library, jsdom | Automated testing |

The Lilita One font is hosted locally; its [license](public/fonts/lilita-one/OFL.txt) and [credits](public/fonts/lilita-one/CREDITS.md) are included.

## Getting Started

### Prerequisites

Git, npm, and Node.js (`^22.22.2 || ^24.15.0 || >=26.0.0`), as required by the project's dependencies.

### Installation

```bash
git clone https://github.com/Yaneerl/Pokedex_Explorer.git
cd Pokedex_Explorer
npm ci
npm run dev
```

Open the local URL displayed by Vite in the terminal. An internet connection is required to load Pokémon data. No separate backend, API key, or `.env` file is needed.

### Production Build

```bash
npm run build
npm run preview
```

For static hosting, configure a fallback to `index.html` for React Router routes so that direct links to individual pages continue to work.

## Project Structure

```text
src/
  components/  Pages and UI components
  hooks/       Data fetching and shared behavior
  utils/       Search, filtering, conversions, and comparison
  types/       TypeScript types and API responses
  styles/      Shared and page-specific styles
  test/        Test configuration and utilities
public/        SVG assets and locally hosted font
docs/          README banner
```

## Testing and Code Quality

The automated tests use Vitest, React Testing Library, and jsdom to cover logic, components, navigation, and data persistence.

| Command | Description |
| --- | --- |
| `npm run test` | Run all tests once |
| `npm run test:watch` | Run tests in watch mode |
| `npm run typecheck` | Check TypeScript types |
| `npm run lint` | Lint the code |
| `npm run build` | Type-check and create a production build |

**Last recorded verification (November 3, 2026):** 183 tests passed, along with type checking, linting, and the production build.

## Documentation

- [PRD.md](PRD.md) — Product requirements and acceptance scenarios.
- [tasks.md](tasks.md) — Work plan, progress, and completion criteria.
- [PROMPTS.md](PROMPTS.md) — Existing project work and prompt log.

## Credits

Pokémon data is provided by [PokéAPI](https://pokeapi.co/). The README banner is an original abstract illustration and contains no official character artwork. Pokémon names, artwork, and related marks belong to their respective rights holders. This is an independent, unofficial educational project and is not affiliated with or endorsed by The Pokémon Company.

