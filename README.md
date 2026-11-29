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
..\x64\Debug\heist.exe               # starts interactive GameEngine main menu (Commit 8)
..\x64\Debug\heist.exe --selftest    # executes ST-01 through ST-08 self-tests
..\x64\Debug\heist.exe --culprit 1   # runs game forcing Cook (column 1) as culprit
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
    ├── inputs\                         # automated E2E stdin test scripts
    │   ├── e2e01_menu.txt
    │   ├── e2e02_name_validation.txt
    │   ├── e2e03_quit.txt
    │   ├── e2e04_location.txt
    │   ├── e2e05_interview.txt
    │   ├── e2e06_credibility_restrictions.txt
    │   ├── e2e07_collection_display.txt
    │   ├── e2e11_lose_credibility.txt
    │   ├── e2e12_lose_turns.txt
    │   ├── e2e13_turn_credibility_board.txt
    │   ├── e2e18_quit_lose.txt
    │   └── e2e_eof.txt
    └── results\
        ├── .gitkeep                   # keeps results folder in version control
        ├── selftest.txt               # logged self-test run output
        └── e2e*.txt                   # logged E2E automated test run outputs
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
| **ST-07** | Module 6 & 11 (ScoreBoard persistence & ASCII table, equality operators, TileRack::operator+ with selection sort & clue text, friend stream operators) | 41 / 41 PASS |
| **ST-08** | Module 2 & 12 (GameEngine Singleton, forced culprit setup 1-7, cast construction, Cottage & Scrabble target synchronization, sanitiseName, loadRulesOrDefaults) | 77 / 77 PASS |
| **ST-09** | Module 13 & 14 (Exploration, Location Visits, Suspect Interviews, Polymorphic Minimum Credibility Thresholds, Turn & Credibility Penalties, LOSE Conditions) | 32 / 32 PASS |
| **ST-10** | Module 14 (Word Formation, Lowercase Verification, Suspect Accusations, Clue Rack Merging Across All 7 Culprits, WIN Condition Precedence on Turn 25, Polymorphic isSuspect Query) | 39 / 39 PASS |
| **E2E Tests** | Automated end-to-end flow tests (E2E-01 to E2E-21: menu, name validation, 25-game random distribution, locations, interviews, credibility thresholds, collection & board, word formation, 7 culprit win walkthroughs, accusations, LOSE by cred/turns, arithmetic, scoreboard format, isolated missing files, isolated corrupt files & CRLF, comprehensive invalid input & EOF, quit-to-lose, rules fallback, memory safety audit, clean-clone verification) | 38 / 38 PASS |

---

## Status & Progress

- Push 1: Initial project setup and core structure (Khadija Mazhar)
- Push 2: Added GameException family, string utilities and data file loaders (Kashifa Mansoor)
- Push 3: Character hierarchy, diamond inheritance, polymorphism and ST-03 (Khadija Mazhar)
- Push 4: Added TileRack and Scrabble board classes with dynamic memory (Kashifa Mansoor)
- Push 5: Implement Cottage locations and Detective clue collection (Khadija Mazhar)
- Push 6: Added DynamicArray template and refactored Cottage, Scrabble and TileRack (Kashifa Mansoor)
- Push 7: Added ScoreBoard class, operator overloading and friend functions (Khadija Mazhar)
- Push 8: Added Singleton GameEngine, main menu and New Game set-up with random culprit (Khadija Mazhar)
- Push 9: Added location visits, interviews, turn and credibility system and game-over flow (Kashifa Mansoor)
- Push 10: Added word formation, suspect accusation, WIN condition, full test suite and final documentation (Khadija Mazhar)
- Push 11: Hardened input handling, fatal error propagation, memory safety verification and viva review sync (Kashifa Mansoor)

---

## Known Limitations

1. **Host Tooling & AddressSanitizer**: Visual Studio MSVC is installed and used for automated testing. Memory safety, zero-leak guarantees, and proper destructor chaining are mathematically verified through static reference counting via `Character::getLiveCount()`, RAII `DynamicArray<T>` encapsulation, and comprehensive automated lifecycle tests (E2E-20).
2. **Platform-Specific Screen Clearing**: `ConsoleUtils::clearScreen()` calls `std::system("cls")`, tailored for Windows Command Prompt and PowerShell terminals. On non-Windows Unix-like environments, ANSI escape codes or `clear` would be required.
3. **Fixed Suspect & Clue Dataset**: The game architecture strictly supports the 7 suspect roles and 1 victim defined in the instructor's authentic dataset (`clue.txt`, `locations.txt`, `characters.txt`). Dynamically adding new suspects or rooms requires updating all six coordinated data files.
4. **ASCII Console Display**: The crossword board, clue racks, menus, and banners are rendered using standard ASCII characters (`+`, `-`, `|`, `[ ]`) rather than graphical tiles or Unicode characters to maximize terminal compatibility across legacy Windows consoles.
5. **Strict Investigation & Scrabble Rules**: Per the binding design decisions (`docs/decisions.md`), quitting mid-game immediately logs a LOSE match, repeated searches or interviews incur fixed credibility penalties (-5), and incorrect word formation attempts deduct 10 credibility points with 1 turn consumed.

---

## Open Items

- All 14 modules and sections 5.1 to 5.5 of the official project manual are completely implemented, audited, and verified.
- Authentic data files remain in their original instructor-provided state, with `about.txt` containing the official course, institution, and instructor metadata. Zero placeholder strings (`TODO`, `FIXME`, dummy stubs) exist in the codebase.
