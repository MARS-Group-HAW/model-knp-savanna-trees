# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

An agent-based model (MARS Group framework, https://www.mars-group.org) that simulates tree growth
in the Savanna ecosystem of Kruger National Park (KNP) and the Bushbuckridge Municipality, South
Africa, developed for the EMSAfrica project. It is used as a submodule of two other MARS models:
the Bushbuckridge Firewood Collection Model and the KNP Elephant Model.

Literature (cite when discussing the science behind the model):
- Lenfers et al. 2022, "Modeling the Future Tree Distribution in a South African Savanna Ecosystem",
  Land 11, 619. https://doi.org/10.3390/land11050619
- Lenfers et al. 2018, "Firewood collection in South Africa", Land 7, 97.
  https://doi.org/10.3390/land7030097

## Running the model

```
cd model/Starter
dotnet run -sm ../../config.json --project Starter.csproj
```

(equivalent to `run.sh` at repo root). `-sm` points at the scenario/config JSON. Output is written
as CSV (`Tree.csv`, `Rafiki.csv`, both gitignored) per `config.json`'s `globals.output` setting, into
the working directory the command was run from. There is no test suite, linter, or build script
beyond the standard `dotnet build` / `dotnet run` over `model/SavannaTrees.sln`.

All four `.csproj` files (`src-gen/SavannaTrees.csproj`, `model/Starter/Starter.csproj`,
`model/DroughtLayer/DroughtLayer.csproj`, `model/HerbivorePressureLayer/HerbivorePressureLayer.csproj`)
target `net10.0` and reference `Mars.Life.Simulations` 4.1.9 (a `netstandard2.0` package, so it's
forward-compatible with any modern TFM). Keep these four in lockstep — a TFM or package-version
mismatch between them produces `NU1201`/`NU1605` restore errors.

`config.json` controls simulation time span, tick length, climate scenario input files (zipped
raster layers under `model_input/`), and the agent input CSV (tree population to load, with
column-to-property `individuals` mappings). Swap between the RCP4.5/RCP8.5 climate scenario zips and
the Bushbuckridge/Skukuza tree CSVs here to change what's simulated — no code changes needed for that.
Every `raster-layer`/`agent` declared in `src/*.mars` needs **both** a `description.AddLayer<T>()` /
`AddAgent<T, SavannaLayer>()` call in `Starter.cs` **and** a matching entry in `config.json`'s
`layers`/`agents` arrays (with a `mapping` for any constructor parameter that has no default) — miss
either and `ModelResolutionException`/`ValidationException` fires at startup. `TreeRaster` and
`Rafiki` were missing both until a 2026-08 fix; if a future `.mars` edit adds a new raster-layer or
agent, wire it into both places.

## Architecture: source of truth is `src/*.mars`, not `src-gen/`

This is the most important thing to understand before editing anything.

- **`src/*.mars`** — hand-written model source in the MARS DSL (an Xtext-based agent-modeling
  language). This is what you edit. `Tree.mars` defines the `Tree` agent's full life cycle;
  `Rafiki.mars` defines a companion "collector" agent that tallies statistics (deaths by cause,
  seed spawns, damage counts) each tick.
- **`src-gen/*.cs`** — C# generated from the `.mars` files by the MARS DSL compiler (an Eclipse/Xtext
  tool, not part of this repo's build pipeline — normally regenerated via the MARS Model IDE).
  **Do not hand-edit files here**; they are marked as generated and any edits will be lost on
  regeneration. If asked to change model behavior, change the `.mars` source and note that
  `src-gen` needs regenerating (or mirror the change manually into `src-gen` if regeneration
  tooling isn't available, calling that out explicitly).
- **`model/`** — the buildable .NET solution (`SavannaTrees.sln`) that references `src-gen` plus
  hand-written C# support projects:
  - `Starter/` — entry point (`Starter.cs`) that wires up layers/agents via `ModelDescription` and
    calls `SimulationStarter.Start`.
  - `DroughtLayer/` — active layer (hand-written C#, not MARS DSL) that accumulates precipitation
    over a simulated year and, if a threshold isn't met, fires a drought event across all `Tree`
    agents (`tree.SufferDrought()`). Region bounding box lives in `DroughtLayer/Config/Territory.cs`.
  - `HerbivorePressureLayer/` — active layer (hand-written C#) that fires yearly herbivore damage
    across trees, with extra configurable damage multipliers targeting specific species/age groups
    (e.g. CA-only or juvenile-only pressure, used for Skukuza-specific scenarios).

Both `DroughtLayer` and `HerbivorePressureLayer` follow the same `ISteppedActiveLayer` shape: they
tick once per simulated day, detect a year boundary, then reach into `SavannaLayer._TreeAgents` to
push an event to every tree.

### Tree agent life cycle (`src/Tree.mars`)

Trees move through `TreeAgeGroup`: `Seed → Seedling → Juvenile → Adult → Death`, driven by
`StemDiameter` thresholds that vary per species (`AN`/`CA`/`SB`/`TT` — see species constants at the
top of the agent). Each tick dispatches to a per-stage growth method (`Seed`, `Seedling`, `Juvenile`,
`Adult`), which apply species-specific growth curves, drought/frost/damage checks, and — for
adults — annual seed spawning (`SpawnSeeds`, tied to a fixed calendar date, spawning at random
bearings/distances around the parent using great-circle math in `GetRelativePosition`).

Damage (from herbivores, drought, or being pushed over) is tracked via `Bark` remaining and
`MyDamageType` (`No/Light/Moderate/Heavy/Extreme`), which scales down growth rate or forces
resprouting. Every death and damage event is reported to the nearest `Rafiki` agent
(`rafiki.SaveDyingReason(...)`, `rafiki.SaveDamageType(...)`) — `Rafiki` is purely a per-tick
statistics collector with no independent behavior of its own, reset to zero counts every tick.

Climate scenario (`IsScenario45not85`, set from `config.json`'s agent `individuals` mapping) toggles
`SeedlingSurvivalRate` and a global `growthBoosterByClimate` multiplier applied across all growth
calculations.

Population density is self-limiting: before a seed can become a seedling, `IsPopulationDensityExceeded`
checks minimum spacing against nearby trees of the same age group/species (thresholds differ by
species and stage) using `nearest Tree where [...]` queries and Haversine-ish distance in
`DistanceTo`.

## Input data

- `model_input/RCP4.5_2010_2050_{pre,temp}.zip`, `RCP8.5_2010_2050_{pre,temp}.zip` — zipped
  precipitation/temperature raster time series for two IPCC climate scenarios, read by the
  `Precipitation`/`Temperature` raster layers declared in `src/Rafiki.mars`'s sibling model header
  (`raster-layer Temperature`, `raster-layer Precipitation` in `Tree.mars`).
- `model_input/tree_bushbuckridge_test_ha.csv`, `tree_skukuza_test_ha.csv`,
  `tree_bushbuckridge/tree_bushbuckridge{1..11}.csv` — initial tree population data
  (`lat;lon;species;diameter;raster`, semicolon-delimited) for the two study sites; the
  `bushbuckridge` set is split into numbered chunks (likely for parallel/partitioned runs).
- `model_input/tree_bushbuckridge_test_ha_raster.asc` — the `TreeRaster` layer's data, an ESRI ASCII
  grid (same format used inside the `Precipitation`/`Temperature` zips). **This is a placeholder**,
  not real GIS data — see Known limitations below.

The MARS raster loader also accepts a bare `.csv` for a raster layer, but don't use it for anything
geographic: that path hardcodes the raster's origin at `(0, 0)` with cell size `1×1` and no header for
real coordinates, so it can't represent WGS84 lon/lat (especially negative latitudes, i.e. anything in
the southern hemisphere) — every lookup would throw `ArgumentOutOfRangeException`. Use `.asc` (or a
`.zip` of dated `.asc` files, for time series) for any layer indexed by real coordinates.

## Known limitations (placeholder data, not scientifically validated)

Two inputs currently in `config.json` were fabricated just to get the pipeline running end-to-end and
must be replaced with real values/data before treating simulation output as ecologically meaningful:

- **`HerbivorePressureLayer` mapping** (`percentageOfTrees: 10`, `damageMultiplier: 1`) — arbitrary
  placeholders; `config.json` never had this entry even though `Starter.cs` has registered the layer
  since 2019, so there's no known-good historical value to fall back to. Get real figures from
  whoever calibrated the Land 2022 paper's herbivore pressure scenarios.
- **`model_input/tree_bushbuckridge_test_ha_raster.asc`** — uniformly "valid" (every cell = 1), so
  `Tree.SpawnSeeds`'s death-zone check never fires. Real deployments presumably have raster geometry
  marking non-habitat (water, roads, etc.) that constrains seed dispersal; this repo has none. The
  README's availability disclaimer (real "model box" deployments no longer distributed here) is likely
  why this asset is missing.

## Availability note

Full model box deployments aren't provided in this repo due to file size limits; large binary
release artifacts must be requested directly (see README.md).
