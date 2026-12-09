# Country Game in Console

A turn-based nation-building strategy game written in C++ for the Windows console. Manage a nation's economy, tax policy, individual citizens across five socioeconomic classes, industrial supply chains, and military forces while competing against autonomous AI bot nations.

> **Historical note:** Built in **July 2021 at age 13**, this was my first major multi-file C++ object-oriented programming project. The source code is preserved as originally written to reflect those early engineering roots.

## Gameplay & Features

- **Turn-Based Nation Management:** Navigate an interactive console menu (`taxes`, `warehouse`, `construction`, `world market`, `population`, `benefits for the population`, `army`, `news`, `world`, and `next move`) to steer your nation turn by turn.
- **Per-Citizen Socioeconomic Simulation:** Every citizen is simulated individually as a `person` instance with a random salary (`0–999`), initial government support (`50–99`), unrest counter (`bunt`), and one of five welfare tiers (`A` through `E`), each with its own living-wage threshold (`750`, `650`, `450`, `300`, `130`). Population grows organically by ~1% each turn.
- **Taxation & Targeted Welfare Benefits:** Set a global tax rate and configure class-specific tax relief (`benefits_for_the_population`) for tiers `A`–`E` to balance treasury income against public approval.
- **Two-Tier Industrial Economy & Public Buildings:**
  - **Small Businesses (`fabric`):** Produce raw resources (`number_1`, `number_2`, `number_3`) for `+100` output per turn.
  - **Processing Factories (`fabric_consumes_resources`):** Consume raw resources (`10`/turn) to manufacture higher-value goods (`number_4`, `number_5`) at `+100` output per turn.
  - **Public Buildings (`public_buildings`):** Increase government support across all citizens (`+3`), with a doubled bonus (`+6`) for a building's favored welfare class.
- **Military & World Conquest:** Recruit and disband three unit tiers (`infantryman`, `artillery`, `tanks`), each with distinct purchase cost, combat power, and per-turn upkeep. Inspect rival AI nations in the `world` menu and launch invasions—stronger armies annex the target's population, half its resource output, and half its treasury, while attacking a stronger rival ends the game in defeat.
- **Autonomous AI Bot Nations:** Three AI-controlled countries (`NAME_0`, `NAME_1`, `NAME_2`) take turns alongside the player, dynamically adjusting taxes based on public support, constructing factories when affordable, hiring troops during economic booms, and disbanding units when income drops.
- **Unrest, Revolutions & Failure States:** Low public approval (`average_support <= 25`) triggers revolutions and popular uprisings, while falling deep into debt (`money < -1000`) causes an army rebellion and ends the run.

## Architecture & Class Hierarchy

The project is organized into modular C++ header and source files using two main inheritance hierarchies plus standalone entity models:

```text
country (core simulation, economy, population, army, revolutions, conquest)
├── country_pleyr (interactive console menus & game-over handling)
└── country_bot   (rule-based AI turn logic)

buildings (base name & cost)
├── fabric (raw resource producer)
│   └── fabric_consumes_resources (input-to-output processing factory)
└── public_buildings (community support with welfare-class affinity)

person (individual citizen: salary, welfare class, living wage, support, unrest)
unit   (military unit: price, combat power, maintenance cost)
```

### File Overview

| File(s) | Responsibility |
| --- | --- |
| `game_country.cpp` | Entry point (`main`), random seed initialization, player turn loop, and `update_all_bot_country()`. |
| `country.h` / `country.cpp` | Base `country` class: turn `update()`, tax collection, resource revenue, army upkeep, `revolution()`, `post_riot_consequences_calculation()`, and `seizure_of_the_country()`. |
| `country_pleyr.h` / `country_pleyr.cpp` | Player subclass implementing all console menus (taxes, warehouse, market prices, construction, population welfare, benefits, army management, news, and world conquest). |
| `country_bot.h` / `country_bot.cpp` | AI nation subclass (`update_game_bot()`) handling automated tax, construction, and military decisions. |
| `buildings.h` / `buildings.cpp` | Base `buildings` class storing `name` and `cost`. |
| `fabric.h` / `fabric.cpp` | `fabric` (primary producers) and `fabric_consumes_resources` (secondary resource-converting factories). |
| `public_buildings.h` / `public_buildings.cpp` | `public_buildings` class boosting population support with double effect for a target welfare tier. |
| `person.h` / `person.cpp` | Individual citizen simulation: salary generation, welfare tier assignment (`A`–`E`), living-wage checks, and government support/unrest updates. |
| `unit.h` / `unit.cpp` | Military unit model storing purchase price, combat power, and per-turn maintenance. |
| `setting.h` | Global game constants: resource names & market prices, building catalogs, unit stats, and initial AI bot nations. |

## Building & Running

This project targets the **Windows console** (it uses `system("cls")` to refresh menu screens) and compiles with any standard C++17 compiler. All console prompts are in English.

### With MSVC (Developer Command Prompt for Visual Studio)

```powershell
cl /EHsc /std:c++17 *.cpp /Fe:country_game.exe
.\country_game.exe
```

### With MinGW / g++

```powershell
g++ -std=c++17 *.cpp -o country_game.exe
.\country_game.exe
```

You can also add all `.h` and `.cpp` files to a Visual Studio **C++ Console App** project and build/run directly from the IDE.

## Reflections

Looking back from today, this codebase captures an exciting milestone: moving from single-file exercises to designing an interconnected multi-file C++ simulation with inheritance, STL containers (`std::list`, `std::map`, `std::vector`, `<algorithm>` lambdas), and emergent gameplay loops. Its rough edges—like placeholder resource names (`number_1`–`number_5`), `system("cls")` screen clearing, and quirky original typos (`country_pleyr`, `ALL_NAME_WALFABE`)—are left untouched as an authentic snapshot of learning systems programming and OOP at 13.
