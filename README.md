# The Locker Heist — OOP Project (Fall 2026)

**CL1004 Object Oriented Programming | Fall 2026**  
**FAST-NUCES Faisalabad-Chiniot Campus**

---

## Game Description

*The Locker Heist* is a console-based detective mystery game written in C++.
A priceless artefact has been stolen from the mansion of Mr. Leonardo.
Seven suspects live under the same roof, but only one is the culprit.
As a detective, you search locations, interview suspects, collect letter
clues, and use them to form two secret words that reveal the culprit's
identity. You must make a correct accusation before your credibility
runs out or your turns are exhausted.

---

## Team

| Name | Roll Number | GitHub |
|------|-------------|--------|
| Khadija Mazhar | 25F-0532 | [khadijamazhar112-hash](https://github.com/khadijamazhar112-hash) |
| Kashifa Mansoor | 25F-0623 | [KashifaM07](https://github.com/KashifaM07) |

---

## Repository

`The-Locker-Heist`

---

## How to Build and Run

### Prerequisites
- **Visual Studio 2022** with the *Desktop development with C++* workload (or MinGW-w64 `g++` with C++17 support)
- Git

### Build in Visual Studio (recommended)
1. Open `TheLockerHeist.sln`
2. Set the solution configuration to **x64 Debug**
3. Press **F5** to build and run  
   The working directory is `TheLockerHeist\` — data files are found automatically.

### Automated Build & Test Suite (PowerShell)
```powershell
# From the repository root
.\tests\run_tests.ps1
```
This script:
1. Locates MSBuild via `vswhere` (or falls back to `g++` if MSVC is not installed).
2. Builds the `Debug|x64` target executable (`heist.exe`).
3. Runs `tests\verify_data_files.ps1` to validate all instructor data files.
4. Runs `heist.exe --selftest` with working directory set to `TheLockerHeist\`.
5. Logs results to `tests\results\selftest.txt`.

### Run manually
```powershell
# From inside the TheLockerHeist folder:
cd TheLockerHeist
..\x64\Debug\heist.exe             # loads and verifies all data files (Commit 2, 3, 4, 5, 6, & 7)
..\x64\Debug\heist.exe --selftest  # executes ST-01, ST-02, ST-03, ST-04, ST-05, ST-06, and ST-07 self-tests
```

---

## Folder Map

```
The-Locker-Heist\
├── TheLockerHeist.sln                  # Visual Studio solution
├── .gitignore
├── .gitattributes
├── README.md
│
├── TheLockerHeist\                     # VS project + runtime working directory
│   ├── TheLockerHeist.vcxproj
│   ├── TheLockerHeist.vcxproj.filters
│   ├── heist.h                         # all declarations
│   ├── heist.cpp                       # all definitions
│   ├── main.cpp                        # driver + self-test harness
│   ├── clue.txt
│   ├── locations.txt
│   ├── characters.txt
│   ├── rules.txt
│   ├── about.txt
│   └── leader\
│       └── scoreBoard.txt
│
├── docs\
│   ├── class-inventory.md              # binding architecture contract
│   └── decisions.md                   # binding design decisions
│
└── tests\
    ├── verify_data_files.ps1           # validates all data files
    ├── run_tests.ps1                   # builds + runs all tests
    └── results\
        ├── .gitkeep                   # keeps results folder in version control
        └── selftest.txt               # logged self-test run output
```

---

## Data Files

| File | Description |
|------|-------------|
| `clue.txt` | 7 culprit roles, each with two 7-8 letter secret words |
| `locations.txt` | 7 searchable rooms with per-role letter clues |
| `characters.txt` | 8 characters (1 victim + 7 suspects) with per-role attributes |
| `rules.txt` | Game parameters (turns, credibility, penalties) |
| `about.txt` | About screen shown from the main menu |
| `leader/scoreBoard.txt` | Persistent leaderboard (Detective, Result, Credibility, Turns_Left, Culprit, Date) |

> **Important:** These files are part of the instructor's dataset.
> Their content, field order, and heading rows must never be changed.

---

## Self-Test Suites

| Suite | Scope | Status |
|-------|-------|--------|
| **ST-01** | Module 1 Foundation Types (Tile, Clue, Location, WordRow, GameState, MenuChoice) | 27 / 27 PASS |
| **ST-02** | Module 6 & 7 (GameException family, StringUtils, DataLoader, Corruption Detection) | 40 / 40 PASS |
| **ST-03** | Module 3 & 9 (Character hierarchy, Diamond inheritance, Factory, Deep Copy, Virtual Destructors) | 20 / 20 PASS |
| **ST-04** | Module 4 & 5 (TileRack parallel arrays, Scrabble jagged 2D array, Raw DMA, Deep Copy, Bounds, Exceptions) | 39 / 39 PASS |
| **ST-05** | Module 4 & 5 (Cottage raw DMA array of pointers, Detective composed racks, Word 1 search & verification) | 34 / 34 PASS |
| **ST-06** | Module 8 (DynamicArray<T> generic container, auto-doubling, deep copy, refactored TileRack/Scrabble/Cottage) | 29 / 29 PASS |
| **ST-07** | Module 6 & 11 (ScoreBoard persistence & ASCII table, equality operators, TileRack::operator+ with selection sort & clue text, friend stream operators) | 36 / 36 PASS |

---

## Status & Progress

- Push 1: Initial project setup and core structure (Khadija Mazhar)
- Push 2: Added GameException family, string utilities and data file loaders (Kashifa Mansoor)
- Push 3: Character hierarchy, diamond inheritance, polymorphism and ST-03 (Khadija Mazhar)
- Push 4: Added TileRack and Scrabble board classes with dynamic memory (Kashifa Mansoor)
- Push 5: Implement Cottage locations and Detective clue collection (Khadija Mazhar)
- Push 6: Added DynamicArray template and refactored Cottage, Scrabble and TileRack (Kashifa Mansoor)
- Push 7: Added ScoreBoard class, operator overloading and friend functions (Khadija Mazhar)
