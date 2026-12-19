# Wave Particle System

**Build interactive canvas waves and particle effects in React.** Use the Vite demo to explore emitters, or see how effects attach to buttons, cards, and other DOM elements.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

## Quick start

```bash
npm install
npm run dev
# Opens at http://localhost:4222 (the port set in vite.config.ts)
```

`src/App.tsx` mounts `WaveParticles`, a `ParticleEmitter` and an `FPSMonitor` inside a `ParticleSystemProvider`. The components live in `components/`, with their context and controllers in `context/` and `controllers/`.

## Features

- Wave animation with background layers and "rogue" particles (`WaveParticles`).
- Particle emitters with burst timing, gravity radius and hue (`ParticleEmitter`).
- Element effect presets and UI pieces such as buttons and form fields (`components/PortfolioEffects.tsx`, [element effects API](docs/ELEMENT_EFFECTS_API.md)).
- An FPS monitor (`FPSMonitor`).
- TypeScript throughout.

## Documentation

The guides are in [docs/](docs/). Several of them are working notes from earlier cleanup passes and may be out of date; the code and this README win where they differ.

- [Quick start](docs/QUICK_START.md) and [project overview](docs/README.md)
- [Development](docs/DEVELOPMENT.md) and [project structure](docs/PROJECT_STRUCTURE.md)
- [Element effects API](docs/ELEMENT_EFFECTS_API.md) and [guide](docs/ELEMENT_EFFECTS_README.md)
- [Visual effects guide](docs/VISUAL_EFFECTS_GUIDE.md) and [examples](docs/VISUAL_EFFECTS_EXAMPLES.md)
- [Migration from Next.js](docs/MIGRATION_GUIDE.md)
- [Documentation index](docs/DOCS_INDEX.md) lists all of them

## Repository map

- `src/`: the Vite app entry (`main.tsx`, `App.tsx`), contexts, controllers, hooks, services and the test setup in `src/test/`.
- `components/`, `controllers/`, `context/`, `config/`, `hooks/`, `lib/`, `utils/`: the particle, wave and UI components and their configuration.
- `app/`: Next.js-style pages (`page.tsx`, `sandbox`, `elements`, `effects-showcase`) from before the move to Vite.
- `docs/`: the guides listed above.
- `vite.config.ts`, `vitest.config.ts`: build and test configuration.

## How to verify

```bash
npm run build       # tsc -b && vite build
npm run test:run    # vitest, one run (tests are src/**/*.test.ts(x))
```

## Status and limitations

Version 0.1.0, no release tagged, no CI. When this section was written, `npm run test:run` failed in all 59 test files (imports such as `./ElementParticleContext` do not resolve) and `tsc -b` reported 69 type errors, so `npm run build` failed at its `tsc -b` step. `vite build` alone completed. `package.json` depends on both `next` and Vite, and several dependencies are pinned to `latest`.

## License

MIT. See [LICENSE](LICENSE).
