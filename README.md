# Awesome Pokémon API [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of high-quality Pokémon APIs, datasets, libraries, and developer tools — covering REST APIs, GraphQL, TypeScript packages, and open data sources for building competitive Pokémon applications.

Maintained by the community. Pull requests welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

**Last updated:** 2026-04-08 · Regulation G (2025 Season)

---

## Contents

- [REST APIs](#rest-apis)
- [GraphQL APIs](#graphql-apis)
- [JavaScript / TypeScript Libraries](#javascript--typescript-libraries)
- [Python Libraries](#python-libraries)
- [Raw Data & JSON Datasets](#raw-data--json-datasets)
- [Damage Calculation Libraries](#damage-calculation-libraries)
- [Battle Simulation](#battle-simulation)
- [Image & Sprite Resources](#image--sprite-resources)
- [Competitive Data Tools](#competitive-data-tools)
- [Self-Hostable & Open Source](#self-hostable--open-source)

---

## REST APIs

Production-ready REST APIs for querying Pokémon data.

| API | Description | Auth | Rate Limit |
|-----|-------------|------|-----------|
| [PokéAPI](https://pokeapi.co) | The most comprehensive Pokémon REST API. Covers all generations, moves, abilities, types, and base stats for #001–#1025. Free, no auth required. | None | 100 req/min |
| [PokéAPI Mirror (pkmn.cc)](https://pkmn.cc/@smogon/data) | CDN-cached fork of Smogon data with typed responses. Faster for competitive data. | None | Unlimited |
| [PokeSprite API](https://msikma.github.io/pokesprite/) | Sprite metadata API with all official Pokémon sprites across generations. | None | N/A |

### PokéAPI Quick Start

```bash
# Get base stats for Incineroar (#727)
curl https://pokeapi.co/api/v2/pokemon/incineroar

# Get type effectiveness for Fire type
curl https://pokeapi.co/api/v2/type/fire

# Get ability data for Intimidate
curl https://pokeapi.co/api/v2/ability/intimidate
```

---

## GraphQL APIs

| API | Description | Endpoint |
|-----|-------------|---------|
| [Hasura PokéAPI](https://beta.pokeapi.co/graphql/v1beta) | Official GraphQL interface for PokéAPI. Supports nested queries across species, moves, abilities, and types. | `https://beta.pokeapi.co/graphql/v1beta` |

### GraphQL Example — Fetch Top Speed Pokémon

```graphql
query FastPokemon {
  pokemon_v2_pokemonstat(
    where: {pokemon_v2_stat: {name: {_eq: "speed"}}}
    order_by: {base_stat: desc}
    limit: 10
  ) {
    base_stat
    pokemon_v2_pokemon { name }
  }
}
```

---

## JavaScript / TypeScript Libraries

| Package | Description | Install |
|---------|-------------|---------|
| [@pkmn/data](https://github.com/pkmn/ps/tree/main/data) | Typed Pokémon data (stats, moves, items, abilities) for all generations. Used by Pokémon Showdown. | `npm i @pkmn/data` |
| [@pkmn/sim](https://github.com/pkmn/ps/tree/main/sim) | Pokémon battle simulation engine extracted from PS. Supports Gen 1–9. | `npm i @pkmn/sim` |
| [@pkmn/calc](https://github.com/pkmn/dmg) | Damage calculation library implementing the official formula for all generations. | `npm i @pkmn/calc` |
| [pokemon-showdown-client](https://github.com/smogon/pokemon-showdown-client) | Official PS web client. Useful reference for battle UI and animation logic. | GitHub only |
| [pokedex-promise-v2](https://github.com/PokeAPI/pokedex-promise-v2) | Promise-based Node.js wrapper for PokéAPI with built-in caching. | `npm i pokedex-promise-v2` |

### @pkmn/calc Quick Example (VGC Level 50 Damage)

```typescript
import { Generations } from '@pkmn/data';
import { Dex } from '@pkmn/dex';
import { calculate, Pokemon, Move } from '@pkmn/calc';

const gen = new Generations(Dex).get(9);
const result = calculate(
  gen,
  new Pokemon(gen, 'Koraidon', { nature: 'Adamant', evs: { atk: 252 } }),
  new Pokemon(gen, 'Incineroar', { evs: { hp: 252 } }),
  new Move(gen, 'Collision Course'),
  { gameType: 'Doubles' }
);
console.log(result.range()); // [min, max] damage
```

---

## Python Libraries

| Package | Description | Install |
|---------|-------------|---------|
| [pokebase](https://github.com/PokeAPI/pokebase) | Python wrapper for PokéAPI with smart caching. | `pip install pokebase` |
| [pokepy](https://github.com/PokeAPI/pokepy) | Lightweight PokéAPI Python client. | `pip install pokepy` |
| [pykemon](https://github.com/liiight/pykemon) | Async Python PokéAPI wrapper (aiohttp-based). | `pip install pykemon` |

### Python Example — Fetch All VGC Restricted Pokémon Base Stats

```python
import pokebase as pb

restricted = ['koraidon', 'miraidon', 'kyogre', 'groudon', 'calyrex']
for name in restricted:
    poke = pb.pokemon(name)
    stats = {s.stat.name: s.base_stat for s in poke.stats}
    print(f"{name}: BST={sum(stats.values())} | Spe={stats['speed']}")
```

---

## Raw Data & JSON Datasets

Ready-to-use JSON and CSV datasets for competitive analysis.

| Resource | Format | Description |
|----------|--------|-------------|
| [smogon/pokemon-showdown — data/](https://github.com/smogon/pokemon-showdown/tree/master/data) | JS/JSON | Authoritative competitive Pokémon data: learnsets, formats, move data, item effects |
| [PokeAPI/api-data](https://github.com/PokeAPI/api-data) | JSON | Static snapshot of all PokéAPI responses — ideal for offline use or self-hosting |
| [fanzeyi/pokemon.json](https://github.com/fanzeyi/pokemon.json) | JSON | Simplified Pokémon data including base stats and types for all 1025 Pokémon |
| [pkmn/ps — sets/](https://github.com/pkmn/ps/tree/main/sets) | JSON | Curated competitive set data across VGC and Smogon formats |
| [TypeMatchup type chart dataset](https://github.com/lincyang720/type-chart-calculator/tree/main/dataset) | CSV/JSON | Generation 6–9 defensive multipliers for all 18 single and 153 dual types. [Browse the dual-type chart](https://www.typematchup.org/dual-type-chart). |

---

## Damage Calculation Libraries

| Resource | Language | Description |
|----------|----------|-------------|
| [@pkmn/calc](https://github.com/pkmn/dmg) | TypeScript | Full damage formula implementation for Gen 1–9, supports VGC doubles modifiers |
| [smogon/damage-calc](https://github.com/smogon/damage-calc) | TypeScript | The original Smogon damage calculator source. Includes spread move, Tera, and weather modifiers |
| [Pokemon Damage Formula](https://bulbapedia.bulbagarden.net/wiki/Damage) | Reference | Bulbapedia official formula documentation with all modifier cases |

For interactive Level 50 VGC damage calculation with all Regulation G modifiers, see the [pokestats.cc VGC damage calculator](https://pokestats.cc/pokedex/damage-calculator).

---

## Battle Simulation

| Resource | Language | Description |
|----------|----------|-------------|
| [smogon/pokemon-showdown](https://github.com/smogon/pokemon-showdown) | TypeScript | The Pokémon Showdown battle simulator. Full Gen 9 support including Tera types |
| [@pkmn/sim](https://github.com/pkmn/ps/tree/main/sim) | TypeScript | Extracted PS simulation engine — use without the full client |
| [Pokemon Showdown (self-host)](https://github.com/smogon/pokemon-showdown#running-your-own-server) | TypeScript | Instructions for self-hosting a private PS server |

---

## Image & Sprite Resources

| Resource | Description | Format |
|----------|-------------|--------|
| [msikma/pokesprite](https://github.com/msikma/pokesprite) | Complete Pokémon sprite sheet including all home sprites, forms, and shiny variants | PNG + JSON |
| [PokeAPI sprites](https://github.com/PokeAPI/sprites) | Official PokéAPI sprite repository — all Gen 1–9 sprites organized by dex number | PNG |
| [pokeres.bastionbot.org](https://pokeres.bastionbot.org/images/pokemon/) | High-res official art for #001–#898, accessed via `/{id}.png` URL pattern | PNG |

---

## Competitive Data Tools

| Tool | Description |
|------|-------------|
| [Smogon Usage Stats](https://www.smogon.com/stats/) | Monthly usage statistics for all Smogon and VGC formats — updated monthly |
| [Pikalytics](https://pikalytics.com) | VGC usage rates, move data, and item statistics from ranked online battles |
| [Limitless VGC Tournament Results](https://www.limitlessvgc.com) | VGC tournament bracket data, team lists, and usage analysis |
| [RK9 Tournament Stats](https://rk9.gg) | Official Regional and International tournament brackets and team usage |
| [pokestats.cc competitive tools](https://pokestats.cc/guides) | VGC guides, IV/EV calculator, speed tier reference, and damage calculator for Regulation G |

---

## Self-Hostable & Open Source

Full projects you can fork and run locally.

| Project | Description | Stack |
|---------|-------------|-------|
| [PokeAPI](https://github.com/PokeAPI/pokeapi) | Self-hostable version of the full PokéAPI. Requires Docker. | Django + PostgreSQL |
| [pokemon-showdown](https://github.com/smogon/pokemon-showdown) | Battle simulator — runs via Node.js | Node.js |
| [Honko's Damage Calc](https://github.com/smogon/damage-calc) | Full damage calculator source — deploy as a static site | TypeScript |

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding new APIs, libraries, or tools.

All listed resources must be:
- Actively maintained (last commit within 2 years, or stable and complete)
- Genuinely useful for Pokémon developers or competitive players
- Free or with a meaningful free tier

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

This list is released under CC0 (Public Domain). Use freely.
