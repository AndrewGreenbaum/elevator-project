# CLAUDE.md

## Project Overview

This is an **Elevator Dispatcher Simulation Game** built in C++ for the University of Michigan EECS183 course. Players (human or AI) manage 3 elevators across 10 floors, picking up and transporting people while minimizing anger explosions to achieve a high satisfaction score. The game runs for up to 100 turns.

## Build & Run

There is no Makefile or build system. Compile manually with g++:

```bash
# Compile all source files
g++ -std=c++11 -o elevator_game main.cpp Game.cpp Building.cpp Elevator.cpp Floor.cpp Person.cpp Move.cpp SatisfactionIndex.cpp AI.cpp test.cpp

# Run the game
./elevator_game
```

The executable names `elevator_game`, `main`, `a.out`, `*.exe`, and `*.out` are all gitignored.

## Testing

Tests live in `test.cpp` in a single `start_tests()` function. No external test framework is used — tests are plain C++ assertions/prints. Tests are invoked by selecting option `[0]` from the game's intro menu.

Currently the test file is a stub with no test implementations.

## Project Structure

All source files are in the project root (flat structure, no subdirectories).

### Core Classes

| File | Class | Role |
|------|-------|------|
| `main.cpp` | — | Entry point: menu flow, file I/O, launches game |
| `Game.h/cpp` | `Game` | Controller: game loop, input handling, save/load |
| `Building.h/cpp` | `Building` | State container: holds elevators[], floors[], time |
| `Elevator.h/cpp` | `Elevator` | Elevator model: floor position, servicing state, movement |
| `Floor.h/cpp` | `Floor` | Floor model: people waiting, up/down request flags |
| `Person.h/cpp` | `Person` | Person model: spawn time, target floor, anger level |
| `Move.h/cpp` | `Move` | Player action: service moves, pickup moves, pass, quit, save |
| `SatisfactionIndex.h/cpp` | `SatisfactionIndex` | Scoring: tracks pickups, explosions, idle time |
| `AI.h/cpp` | `AI` | AI player stub (not implemented for Core) |
| `BuildingState.h` | `BuildingState` | Read-only snapshot of game state for AI decision-making |
| `Utility.h` | — | Global constants (capacities, counts, filenames) |
| `test.cpp` | — | Test harness (stub) |

### Data Files (`.in`)

Game scenario files define elevator initial states and person spawn events:

- `new.in` — Default new game scenario
- `save.in` — Saved game state
- `game.in` — Working copy used during active gameplay
- `morningPeacefulGame.in`, `morningNormalGame.in`, `eveningMellowGame.in` — Themed scenarios
- `randomGame.in`, `randomShortGame.in` — Random event scenarios

**File format:**
- Lines 1-3: Elevator states (e.g., `0w` = floor 0 waiting, `6s8` = floor 6 servicing to floor 8)
- Lines 4-6: Duplicate elevator states (loading format)
- Lines 7+: Person spawn events, one per turn

**Person format:** `TfCtAa` — e.g., `5f2t9a1` means spawn at turn 5, floor 2, target floor 9, anger 1.

## Key Constants (Utility.h)

| Constant | Value | Meaning |
|----------|-------|---------|
| `NUM_ELEVATORS` | 3 | Elevators in the building |
| `NUM_FLOORS` | 10 | Floors (0-indexed) |
| `ELEVATOR_CAPACITY` | 10 | Max people per elevator |
| `MAX_PEOPLE_PER_FLOOR` | 10 | Max people waiting per floor |
| `MAX_ANGER` | 10 | Anger threshold (person explodes) |
| `MAX_TURNS` | 100 | Game length |
| `TICKS_PER_ANGER_INCREASE` | 5 | Ticks between anger increments |
| `POINTS_LOST_PER_EXPLOSION` | -10 | Score penalty per explosion |

## Architecture Notes

- **MVC-style**: `Game` is the controller, `Building`/`Floor`/`Elevator`/`Person` are models, console output is the view
- **Tick-based simulation**: Each turn calls `tick()` on Building, which cascades to Elevators, Floors, and People
- **Move parsing**: Compact string notation — `e1f5` (elevator 1 to floor 5), `e2p` (elevator 2 pickup)
- **Fixed-size arrays**: Collections use C-style arrays with constant bounds, not STL containers

## Code Conventions

- **DO NOT MODIFY header files** — All `.h` files have explicit "DO NOT MODIFY" banners. Implementation goes in `.cpp` files only.
- **RME documentation**: Every public method uses Requires/Modifies/Effects contract comments in headers
- **Naming**: PascalCase for classes, camelCase for methods and variables
- **Enums**: Strongly-typed `enum class` for game choices (`IntroChoice`, `AIChoice`, `GameChoice`, `QuitChoice`)
- **Const correctness**: Read-only methods are marked `const`
- **Include guards**: Traditional `#ifndef _FILENAME_H_` style
- **No external dependencies**: Standard library only (`iostream`, `fstream`, `string`, `sstream`, `cmath`, `cassert`)

## Important Constraints

- This is a **course project** — some functions contain TODO stubs for student implementation
- The `AI.cpp` functions (`getAIMoveString`, `getAIPickupList`) return empty strings and are left for extension
- No CI/CD pipeline exists
- No linter or formatter configuration — code style is manually maintained
