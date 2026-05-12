# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

`MOI_test` is a SQLRooms + kepler.gl benchmark workspace evaluating whether the MOI map stack runs smoother with a single SQLRooms DuckDB connector + shared scenario-driven queries + kepler.gl rendering (replacing the older per-layer DuckDB + custom deck.gl flow). Layers under evaluation: `Trips`, `Arc`, `Heatmap`, `Boundary`, plus a `Flowmap` feature.

Node 22+, npm 10+. Root is an npm workspace with `frontend/` and `backend/`.

## Commands

Run from repo root unless noted.

- `npm run dev:backend` — starts the static parquet server on `http://localhost:7780` (uses `node --watch`).
- `npm run dev:frontend` — starts Vite dev server on `http://localhost:5173`.
- `npm run build` — runs `tsc -b && vite build` in `frontend/` (with `NODE_OPTIONS=--max-old-space-size=4096`).
- `npm run lint` — ESLint on `frontend/`.
- `npm run test` — `vitest --run` in `frontend/`.
- Single test: `npm --workspace frontend run test -- tests/transforms.test.ts` (or pass a `-t "name"` filter).
- Type-check only: `npm --workspace frontend run type-check`.

The frontend reads parquet from `VITE_DATA_BASE_URL` (defaults to `http://localhost:7780/data`), so the backend must be running before the frontend can load datasets.

## Architecture

### Data flow

1. `backend/server.mjs` is a small Node HTTP server that serves files under `backend/static/` at `/data/*` with range-request support. Only static parquet/geojson files — no queries happen server-side.
2. The frontend's SQLRooms room (`frontend/app/store.ts`) is configured with a WASM DuckDB connector and a list of parquet URLs as `dataSources`. SQLRooms preloads those URLs into DuckDB tables.
3. Scenario state (`frontend/app/`) drives shared SQL queries against those tables. Two source queries do most of the work:
   - trip source → feeds `Trips` and `Heatmap` layers
   - arc source → feeds the `Arc` layer
4. Query results are transformed into kepler-friendly datasets and pushed into the kepler slice, which renders the map. Some layers also produce custom deck.gl layers that are passed into the kepler `KeplerMapContainer`.

### Store composition (`frontend/app/store.ts`)

The store is a single Zustand store built from three slices via `createRoomStore<RoomState>`:
- `createRoomShellSlice` — SQLRooms room shell (config + DuckDB connector).
- `createKeplerSlice` — kepler.gl integration.
- `createAppSlice` — the `moi` namespace (scenario, mobility, playback, run, benchmarks).

`createAppSlice` nests its sub-slices under `state.moi`. Any new app-level action goes inside one of those slices and is exposed through `AppSliceState` (`frontend/app/appStoreTypes.ts`). The slice pattern is "state object + action functions colocated", split by domain:
- `scenarioSlice` — dataset selection, draft/apply, scenario diffing.
- `mobilitySlice` — layer/mode visibility, opacity, selected arc/flow.
- `playbackSlice` — time playback (play/pause/tick/seek, time scale, view range).
- `runSlice` — benchmark entries, run status, refresh-target computation.

The `draft` vs `applied` split matters: UI mutates `draft`, then `applyDraft()` snapshots it into `applied` with a bumped `requestId`. Data fetching keys off `applied`, so background queries don't refire on every keystroke.

### Scenario sync (`frontend/components/mapLayers/`)

`MapLayers.tsx` is the map composition root. It owns two `useRef` caches (`tripCacheRef`, `arcCacheRef`) keyed by `scenarioCacheKey = datasetId + modes`. These caches are shared across:
- `ScenarioDataSync` — runs `useSql` for the trip and arc source queries, fills the caches, pushes data into kepler, and computes playback histogram bins. Composed from hooks in `mapLayers/scenario/` (`useScenarioSourceSync`, `useTripDataSync`, `useArcDataSync`, `useKeplerDatasetSync`, `useScenarioRunCompletion`).
- Per-layer `useXxxCustomLayers` hooks (in `components/layers/<layer>/`) — derive deck.gl custom layers from the cached rows.

When adding a new map layer:
1. Add the cache shape if the layer has its own source data, or reuse the trip/arc cache.
2. Build SQL in `<layer>/xxxSql.ts`, a row-to-layer transform in `xxxTransform.ts`, and a `useXxxCustomLayers` hook returning the deck.gl layers.
3. Wire the hook into `MapLayers.tsx` so its layers join the `customLayers` array.
4. If the layer feeds kepler (not just deck custom layers), also extend `services/kepler/datasets.ts` and `services/kepler/config.ts`.

### Datasets and modes

- `constants/datasets.ts` is the single source of truth for parquet URLs, DuckDB table names, and row-limit overrides per preset (`100` / `2000` / `5000` / `9000`). `getPresetRoomDataSources(id)` returns the SQLRooms `UrlDataSource[]` for a preset. The `100` preset uses a dedicated trip parquet but limits arc rows from the 9000 arc parquet because no standalone 100-arc file exists.
- `constants/modes.ts` defines the four travel modes (Walk/Car/Bus/Rail) with colors and helpers used by both SQL filter generation (`buildModeOverlapCondition`) and kepler color ranges.

### Flowmap feature

`features/flowmap/` is self-contained: its own SQL builder, transform, types, data hook, and layer hook. It plugs into `MapLayers.tsx` the same way as the layer hooks but lives outside `components/layers/` because it's a heavier feature (flowmap.gl rendering, selection state, hover tooltip).

### Tests

Vitest with jsdom (`frontend/vite.config.ts`). Tests live in `frontend/tests/` and only cover pure logic (transforms, scenario controller, cache builders) — no component tests yet. `setupTests.ts` wires testing-library matchers.

## Conventions to follow

- Every source file begins with a single-line Traditional Chinese comment describing the file's purpose. Match this when adding new files in the existing modules.
- Use `type` imports (`import type ...`) — the ESLint config enforces `@typescript-eslint/consistent-type-imports`.
- Scenario-driven code keys off `applied.requestId`. When adding async work, gate it on `applied` (not `draft`) and report completion via `completeRun(requestId, counts, status)`.
- Prefer extending an existing slice over adding a new top-level store property. Public action signatures live in `AppSliceState` in `appStoreTypes.ts`.
