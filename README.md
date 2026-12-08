# Kata 2 – Input, output and data loading with Java streams

## 1. Goal

This kata practises **input/output in Java**. The program reads a small dataset of NBA players through a `Reader`/`InputStream`, turns every row into a domain entity, calculates a summary and writes the result to an `OutputStream`.

The summary is the **salary earned per point scored** by each player during the season:

```
earningsPerPoint = salary / (gamesPlayed × pointsPerGame)
```

The main learning goals are:

- Read data from **different sources** (a file and memory) with the same loading logic.
- Write the result to **different destinations** (the console and a file) without changing the calculation.
- Convert text rows into domain objects and handle format errors without the program failing in an opaque way.
- Apply **hexagonal architecture (ports and adapters)**. Data loading, transformation and output writing are kept separate, so the calculation does not know where the data comes from or where it goes.

## 2. Requirements and dependencies

| Item | Version | Purpose |
|---|---|---|
| JDK | 26 or later (`pom.xml` targets Java 26; `static void main()` needs Java 25+) | Compile and run |
| Maven | 3.x | Build tool |
| External libraries | None | Only the standard Java library (`java.io`, `java.util`) is used |

## 3. How to build and run

```bash
git clone https://github.com/Shadowdark80/kata2.git
cd kata2
mvn clean compile
```

Then open the project in **IntelliJ IDEA**, check in *File → Project Structure* that the Project SDK and the language level are Java 26, and run `software.ulpgc.katas.Main`.

**Input dataset.** The program reads `nba_players_full_stats.csv` from the **project root** (the working directory). The CSV files are not committed to the repository, so create this file before running the program, using the content in [section 5](#5-dataset-and-output-format).

When the program runs, it:

1. Reads `nba_players_full_stats.csv` (file source), writes the summary to the **console** (`System.out`) and writes it in CSV format to the **file** `nba_salary_per_point.csv`.
2. Reads a small dataset stored in a `String` (memory source) and writes its summary to the **console**.

## 4. Project structure and main classes

```
src/main/java/software/ulpgc/katas
├── Main.java                                     # Connects the sources, the use case and the destinations
├── application                                   # Business rules: plain Java, knows nothing about files or consoles
│   ├── domain/model/Player.java                  # Entity: one row of the dataset (name, team, pointsPerGame, salary, gamesPlayed)
│   ├── ports/in/PlayerDeserializer.java          # Input port: turns a Reader into a list of players
│   ├── ports/out/DataSerializer.java             # Output port: writes the summary to an OutputStream
│   └── usecases/SalaryPerPoint.java              # Transformation: salary earned per point for each player
└── infrastructure/adapters                       # Connection with the outside world
    ├── ReaderFactory.java                        # Creates the input source: from a file or from memory
    ├── PlayerLoader.java                         # CSV loader: skips the header, ignores blank and invalid rows
    ├── StreamSerializer.java                     # Writes the summary as readable text ("Player -> value$")
    └── CsvStreamSerializer.java                  # Writes the summary as CSV ("playerName,earningPerPoint")
```

**Dependency rule:** `infrastructure` depends on `application`, never the other way round. `SalaryPerPoint` does not open files or know the destination: it receives a `List<Player>` and returns a `Map<String, Double>`. The separator, the header and the concrete source belong to the input adapter (`PlayerLoader`).

**Error handling:**

| Situation | Behaviour |
|---|---|
| The input file does not exist | `ReaderFactory` throws `FileNotFoundException: The file do not exits: <path>` |
| A row has fewer than 5 columns | The row is ignored and `Fila ignorada por falta de columnas: <row>` is printed to `System.err` |
| A numeric field cannot be parsed | The row is ignored and `Error de formato en la fila: <row>` is printed to `System.err` |
| Blank line | Ignored |
| No valid data | The serializers write `No hay datos disponibles` |
| `null` OutputStream | `IllegalArgumentException: El OutputStream no puede ser nulo` |

## 5. Dataset and output format

### Input: `nba_players_full_stats.csv`

```csv
name,team,pointsPerGame,salary,gamesPlayed
LeBron James,Lakers,25.7,47607350,71
Anthony Davis,Lakers,24.9,40600080,76
Stephen Curry,Warriors,26.4,51915615,74
Klay Thompson,Warriors,17.9,43219440,77
Jayson Tatum,Celtics,26.9,32600060,74
Jaylen Brown,Celtics,23.0,31830357,70
Kevin Durant,Suns,27.1,47649433,75
Devin Booker,Suns,27.1,36016200,68
Giannis Antetokounmpo,Bucks,30.4,45640084,73
Damian Lillard,Bucks,24.3,45640084,73
Luka Doncic,Mavericks,33.9,40064220,70
Kyrie Irving,Mavericks,25.6,37037037,58
Joel Embiid,76ers,34.7,47607350,39
Tyrese Maxey,76ers,25.9,4343920,70
Nikola Jokic,Nuggets,26.4,47607350,79
Jamal Murray,Nuggets,21.2,33833400,59
Shai Gilgeous-Alexander,Thunder,30.1,33386850,75
Chet Holmgren,Thunder,16.5,10386000,82
Anthony Edwards,Timberwolves,25.9,10932520,79
Karl-Anthony Towns,Timberwolves,21.8,36016200,62
De'Aaron Fox,Kings,26.6,32600060,74
Domantas Sabonis,Kings,19.4,30600000,82
Donovan Mitchell,Cavaliers,26.6,32600060,55
Darius Garland,Cavaliers,18.0,34000000,57
Jimmy Butler,Heat,20.8,45183960,60
Bam Adebayo,Heat,19.3,32600060,71
Jalen Brunson,Knicks,28.7,26346666,77
Julius Randle,Knicks,24.0,28226880,46
Trae Young,Hawks,25.7,40064220,54
Dejounte Murray,Hawks,22.5,17714000,78
```

### Console output (first lines)

```
-- 1. Prueba con archivo local --
Ganancias por punto, 
LeBron James -> 26090,51$
Anthony Davis -> 21454,28$
Stephen Curry -> 26574,33$
...
Dejounte Murray -> 10093,45$
Archivo CSV generado con éxito: <project root>/nba_salary_per_point.csv

-- 2. Prueba con origen de memoria --
Ganancias por punto, 
Lebron James -> 26857,14$
Stephen Curry -> 21978,02$
```

The console uses the default locale of the machine, so the decimal separator may be `,` or `.`.

### File output: `nba_salary_per_point.csv` (first lines)

```csv
playerName,earningPerPoint
LeBron James,26090.51
Anthony Davis,21454.28
Stephen Curry,26574.33
Klay Thompson,31357.06
```

The CSV file always uses `.` as the decimal separator (`Locale.US`).

Example of the calculation for LeBron James: `47607350 / (71 × 25.7) = 26090.51`.

## 6. Explanatory video

Video (max. 7 minutes): **TODO: add link**

## 7. Kata repetitions

The kata was repeated three times with the same goal and the same structure (loader, entity, transformation and writer). Each repetition is in its own branch, with one commit per record, interface or class:

| Repetition | Branch |
|---|---|
| 1 | `develop1` |
| 2 | `develop2` |
| 3 | `develop3` |
| Final | `master` |

**Small variation introduced:** a `ReaderFactory` class creates the input source either from a physical file (source 1) or from a `String` in memory (source 2). The same result is sent both to the console and to a new local file, `nba_salary_per_point.csv`. Between repetitions there are only small changes in names and formatting; the behaviour is the same.

## 8. Verification

The program was verified manually by running `Main` with the different streams:

- **Correct file:** the 30 players of `nba_players_full_stats.csv` are loaded and the salary per point is printed for each one. For example, LeBron James gives `47607350 / (71 × 25.7) = 26090.51`.
- **Memory source (`StringReader`):** the same `PlayerLoader` and `SalaryPerPoint` process the data stored in a `String` and give the expected values (`Lebron James -> 26857,14$`, `Stephen Curry -> 21978,02$`).
- **Two destinations:** the same `Map` calculated once by the use case is written by two different serializers, to the console (`System.out`) and to a file (`FileOutputStream`), without changing the transformation.
- **File that does not exist:** if `nba_players_full_stats.csv` is not in the working directory, the program stops with `FileNotFoundException: The file do not exits: <path>`.
- **Invalid rows:** the header, blank lines, rows with fewer than 5 columns and rows with non-numeric values are skipped with a message on `System.err`, and the rest of the players are still processed.
- **Order and source independence:** the use case calculates each player independently, so the value for each player does not change if the file is reordered or the data comes from another source.
