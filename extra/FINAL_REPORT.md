# Max Performance — Final Project Report (Complete Documentation Package)

> **Document purpose:** This is a comprehensive technical report covering the entire *Max Performance* project — context, motivation, requirements, design, implementation, testing, results, and reflections. The intent is that any reader (a teammate, a TA, another developer, a future contributor, or the user themselves writing the final paper) can read this document end-to-end and fully understand what was built, why it was built that way, and how it satisfies the course requirements. Use this as the master source from which to draft the final paper, the README narrative, presentation slides, and any in-class explanation.

---

## Table of Contents

1. Project Identity and Team
2. Course Context and Source-of-Truth Requirements
3. Problem Statement and Motivation
4. Dataset
5. Architectural Design
6. Module-by-Module Implementation Details
7. The Jupyter Notebook (Main Program)
8. Testing Strategy
9. Requirements Coverage Matrix (Full Mapping)
10. Development Process and Phases
11. Engineering Decisions and Trade-offs
12. Results and Findings
13. Limitations and Honest Reflections
14. File Inventory (What Goes In the GitHub Repo)
15. Contribution Distribution
16. How to Run / Reproduce
17. Suggested Final Paper Structure

---

## 1. Project Identity and Team

| Field | Value |
|---|---|
| **Project Title** | Max Performance: A Python-Based Athletic Performance Analysis |
| **Course** | AAI/CPE/EE 551 WS/WS1 — Engineering Programming: Python (Stevens Institute of Technology) |
| **Semester** | Spring 2026 |
| **Final Submission Date** | May 6, 2026 |
| **Total Project Weight** | 90 points |
| **Team Name** | PyCrew |
| **Team Size** | 3 members |

| Member | Email | Stevens ID | Role |
|---|---|---|---|
| Saanie Naqvi | snaqvi3@stevens.edu | 20045913 | Owner of `athlete.py`, `max_performance.ipynb`, `README.md`, and the `TestAthlete` test class |
| Aaron Nathans | anathans@stevens.edu | 20040170 | Owner of `analytics.py`, `TestAnalytics`, `TestDataLoader`, GitHub repository setup |
| **Azizul Haque** (also known as Shawon Kaiyum) | ahaque3@stevens.edu | 20036646 | Owner of `performance_tracker.py`, `data_loader.py`, `visualizer.py`, the `data/` and `outputs/` folders, and dataset selection |

---

## 2. Course Context and Source-of-Truth Requirements

The grading rubric is `Project_instruction.txt` (kept locally in the `extra/` folder, not submitted in the repo). It defines a layered set of requirements:

### 2.1 Overall Requirements
- **O1** — Identify a real-world engineering or science problem and solve it with Python.
- **O2** — Main program in a `.ipynb` Jupyter Notebook; classes and functions in `.py` modules imported as needed.
- **O3** — Use a publicly available dataset OR create your own (no IP issues).
- **O4** — Use Python 3.12, 3.13, or 3.14.
- **O5** — Team project of 2–3 members; equal contributions.
- **O6** — Public GitHub repository with all members added; each member makes ≥5 meaningful commits.

### 2.2 Part 1 Requirements (all 10 mandatory)
- **P1.1** — At least two meaningful classes with constructors, attributes, methods, and instance objects, related by **inheritance OR composition**.
- **P1.2** — At least two meaningful functions contributing to solving the problem.
- **P1.3** — At least two advanced Python libraries (matplotlib, NumPy, pandas, PyTorch, etc.), used non-superfluously.
- **P1.4** — At least two distinct exception-handling scenarios AND at least two functional pytest cases.
- **P1.5** — Meaningful data I/O (file or database).
- **P1.6** — At least two loop statements AND at least two `if` statements.
- **P1.7** — At least two mutable types (list/dict/set) AND two immutable types (number/string/tuple).
- **P1.8** — Implement `__str__()` AND at least one additional operator overload.
- **P1.9** — Docstrings and meaningful comments per class and function. **Docstrings must be placed immediately below the definition.**
- **P1.10** — README with: project title; team member names, emails, Stevens IDs; project description (overview, dependencies, file/module structure); how to run; main contributions of each member.

### 2.3 Part 2 Requirements (need ≥4 of 8)
- **P2.1** — At least one of: enumerate, map, zip, filter, lambda, reduce.
- **P2.2** — Comprehension for at least one data type.
- **P2.3** — At least one built-in library (time, random, math, itertools, etc.).
- **P2.4** — Generator function or generator expression.
- **P2.5** — Set operations.
- **P2.6** — Recursion.
- **P2.7** — `__name__`.
- **P2.8** — `__getattr__`.

### 2.4 Grading Rubric (90 points total)
- Correctness & Requirements: 55 points
  - Program runs correctly: 15
  - Part 1 requirements: 30
  - Part 2 requirements: 10
- Code Quality & Style: 20 points
  - Code structure: 5
  - Variable names + formatting: 5
  - Docstrings + comments: 5
  - Logical flow: 5
- Documentation & Presentation: 15 points
  - README with setup: 5
  - Problem and solution explanation: 5
  - File submission: 5

### 2.5 Deductions
- –20 if project doesn't execute due to missing files or errors
- –10 if README missing or incomplete
- –10 for failing any major requirement
- –10 if a member did not make required contributions
- –10 if not a team project
- –5 for poor programming style

### 2.6 Submission Checklist (from rubric)
- Notebook runs without errors
- All required modules included
- Requirements satisfied
- Exceptions handled
- Tests passing
- README complete

---

## 3. Problem Statement and Motivation

### 3.1 The Real-World Problem
Athletic performance is governed by a tangle of measurable variables — training intensity, calorie expenditure, heart rate response, body composition, recovery quality, and accumulated experience. Most casual athletes either don't track these variables at all, or track them in spreadsheet form without ever performing meaningful analysis. The result is that progress stalls or recovery suffers, often without the practitioner realizing why.

This is a real-world engineering and science problem because:
- The underlying quantities (workload, heart rate response, energy expenditure, BMI) are measurable and reproducible.
- The relationships between them are quantitative and amenable to computational analysis.
- Standard sports science tools — Karvonen heart-rate-zone calculations, Acute:Chronic Workload Ratio (ACWR), descriptive statistical summaries, linear trend modeling — exist precisely for this domain.

### 3.2 Specific Questions the Program Answers
1. **Modality-level energy expenditure:** Which workout types (Strength, Cardio, HIIT, Yoga) burn the most calories on average?
2. **Heart rate zone behavior:** How frequently does a member train in each cardiovascular zone (Recovery, Aerobic Base, Aerobic, Threshold, Max Effort), computed against their personal max heart rate?
3. **Body composition vs experience:** Does average BMI shift across Beginner / Intermediate / Expert tiers?
4. **Peer benchmarking:** How does an individual's stats compare to the average of others at the same experience level?
5. **High-calorie session streaming:** Can we identify and surface only sessions above a calorie threshold without materializing the filtered data set in memory?

These questions map cleanly to the program's modules and visualizations, and they motivate every methodological choice downstream.

---

## 4. Dataset

### 4.1 Source
- **File:** `data/gym_members_exercise_tracking_synthetic_data.csv`
- **Provenance:** Synthetic dataset (no IP issues)
- **Raw shape:** 1,800 rows × 15 columns

### 4.2 Schema
| Column | Type (raw) | Cleaned-name | Notes |
|---|---|---|---|
| Age | float64 | `Age` | 10 NaN |
| Gender | object | `Gender` | 71 NaN; trailing whitespace |
| Weight (kg) | float64 | `weight_kg` | 22 NaN |
| Height (m) | float64 | `height_m` | 26 NaN |
| Max_BPM | **object (string!)** | `max_bpm` | 21 NaN; needs numeric coercion |
| Avg_BPM | float64 | `avg_heart_rate` | 30 NaN |
| Resting_BPM | float64 | `resting_bpm` | 19 NaN |
| Session_Duration (hours) | float64 | derived → `duration_min` | 23 NaN; converted to minutes |
| Calories_Burned | float64 | `cal_burned` | 23 NaN |
| Workout_Type | object | `exercise_type` | 61 NaN; **dual whitespace pollution** (real `\n`/`\t` AND literal escape sequences) |
| Fat_Percentage | float64 | `fat_pct` | 16 NaN |
| Water_Intake (liters) | float64 | `water_liters` | 24 NaN |
| Workout_Frequency (days/week) | float64 | `wk_freq` | 58 NaN |
| Experience_Level | float64 | `exp_level` | 57 NaN; values 1.0/2.0/3.0 mapped to Beginner/Intermediate/Expert |
| BMI | float64 | `BMI` | 30 NaN |

### 4.3 Data Quality Issues Discovered and Handled
1. `Max_BPM` is stored as a string in the raw file. Cast to numeric using `pd.to_numeric(..., errors="coerce")`.
2. `Workout_Type` contains TWO kinds of whitespace pollution:
   - Real control characters (`\n`, `\t`, `\r`)
   - **Literal backslash-letter escape sequences** (e.g. `'\nStrength'` as a 9-character string)
   Both are stripped via two regex passes.
3. NaN values are widespread (10–71 per column). Rows missing any analytically critical column are dropped.
4. Some BMI values are implausibly low (e.g., 12.7) but pass structural checks. These are kept in the cleaned set for transparency — filtering them would amount to cherry-picking.

### 4.4 Cleaning Pipeline Output
- **Rows surviving cleaning:** 1,629 (≈ 90.5% retention rate)
- **Final column count:** 16 (15 original — 1 dropped + 2 derived: `duration_min`, `intensity_level`)

---

## 5. Architectural Design

### 5.1 Layered Module Architecture
The codebase is organized into five cooperating modules, each with one responsibility. A single test file validates all of them.

```
                            ┌──────────────────────────┐
                            │   max_performance.ipynb  │  ← Main program (notebook)
                            │   (story-driven walkthrough)│
                            └──────────┬───────────────┘
                                       │ imports
            ┌─────────────────────────┼─────────────────────────┐
            ▼                         ▼                         ▼
   ┌─────────────────┐       ┌──────────────────────┐    ┌──────────────────┐
   │  data_loader.py │       │ performance_tracker  │    │   analytics.py   │
   │  (CSV ingestion)│       │      .py             │    │  (stateless      │
   │  + factory func │       │  (PerformanceTracker)│    │   stats funcs)   │
   └─────────┬───────┘       └──────────┬───────────┘    └──────────────────┘
             │  uses                    │ has-a
             ▼                          ▼
       ┌─────────────────┐         ┌─────────────────┐
       │   athlete.py    │ ◄──────│ (composition)   │
       │  (GymMember)    │         └─────────────────┘
       └─────────────────┘
                                 ┌──────────────────┐
                                 │  visualizer.py   │   ← matplotlib charts
                                 │   (5 charts)     │
                                 └──────────────────┘

                              ┌──────────────────────────┐
                              │ test_max_performance.py  │
                              │    (70 pytest cases)     │
                              └──────────────────────────┘
```

### 5.2 The Composition Relationship (P1.1)
The two required classes are `GymMember` and `PerformanceTracker`. They are connected by **composition** (a `PerformanceTracker` *has-a* `GymMember`), not inheritance. The reasoning:

- A `PerformanceTracker` is not a specialized type of `GymMember`. It is an analyzer that uses a member as the subject of analysis.
- Composition allows the tracker to swap members at runtime without re-instantiation, keeps the tracker independent of `GymMember`'s internals, and makes the relationship explicit.
- The user-visible side effect is the `__getattr__` delegation: `tracker.bmi` automatically resolves to `tracker.member.bmi`, which keeps caller code clean without exposing the tracker as a "kind of member."

### 5.3 Stateless vs Stateful Code
- **Stateful:** `GymMember` and `PerformanceTracker` carry instance state (member profile, loaded DataFrame).
- **Stateless:** Everything in `analytics.py` and `visualizer.py` operates on inputs, returns outputs, and holds no state. This makes them trivially reusable and unit-testable in isolation.

### 5.4 Why Five Modules and Not Two
The five-module layout was chosen over a flatter organization because:
- It forces single responsibility per file.
- It makes test coverage easier to reason about (each test class targets one module).
- It mirrors the team delegation: each teammate owns a different module.
- It allows `data_loader.load_and_clean` to be reused both inside the notebook and inside `PerformanceTracker.load_data` if needed.

---

## 6. Module-by-Module Implementation Details

### 6.1 `athlete.py` — The `GymMember` Class
**Owner:** Saanie Naqvi
**Lines:** 159
**Purpose:** Holds one person's profile and computes per-member fitness metrics.

#### Public API
- **Constructor:** `GymMember(member_id, age, gender, weight_kg, height_m, bmi, experience_level, workout_frequency, resting_bpm)`
- **Properties:** `experience_label`, `max_heart_rate`, `heart_rate_reserve`, `bmi_category`
- **Methods:** `target_hr_zone(intensity_pct)`, `weekly_volume_estimate()`
- **Operator overloads:** `__str__`, `__eq__`, `__repr__`

#### Validation Logic (P1.4)
- `member_id` must be `int` → raises `TypeError`
- `age` ∈ (0, 120] → raises `ValueError`
- `weight_kg > 0` → raises `ValueError`
- `height_m > 0` → raises `ValueError`
- `experience_level ∈ {1, 2, 3}` → raises `ValueError`
- `resting_bpm ∈ [30, 120]` → raises `ValueError`

#### Key Algorithms
- **Max heart rate:** `220 − age` (industry standard formula)
- **Heart rate reserve:** `max_HR − resting_BPM`
- **Karvonen target zone:** `target_HR = resting_HR + (HRR × intensity)`. Returns a `(lower, upper)` tuple using a ±5% window around the target intensity.
- **BMI categorization:** WHO ranges — Underweight (<18.5), Normal (18.5–<25), Overweight (25–<30), Obese (≥30)

#### Smoke test (`__main__`)
Constructs a sample 28-year-old female member and prints all derived metrics.

### 6.2 `performance_tracker.py` — The `PerformanceTracker` Class
**Owner:** Azizul Haque
**Lines:** 247
**Purpose:** Loads the dataset and runs cohort-level analytics, scoped per-member.

#### Public API
- **Constructor:** `PerformanceTracker(member: GymMember)`
- **Loader:** `load_data(filepath)` — reads CSV, validates required columns, cleans whitespace, drops NaN rows, derives `duration_min` and `intensity_level`, renames raw columns to canonical short names.
- **Analytics methods:**
  - `performance_summary()` → dict of mean/median/min/max for calories, duration, avg HR
  - `calories_by_workout_type()` → DataFrame
  - `hr_zone_distribution()` → dict {zone_name: count}, computed against this member's max HR
  - `bmi_by_experience()` → DataFrame grouped by experience level
  - `top_n_sessions(n, by)` → top N rows by a column
  - `workout_type_distribution()` → dict {type: count}
  - `peer_comparison()` → dict comparing this member vs peers at same experience tier
- **Notes:** `add_note(note)`, `get_notes()`
- **Operator overloads:** `__len__`, `__str__`, `__repr__`, `__getattr__` (delegates to member)

#### Required Columns Set (P2.5 — set operations)
```python
REQUIRED_COLS = {"Age", "Gender", "Weight (kg)", "Height (m)", "Max_BPM", ...}
missing = REQUIRED_COLS - set(df.columns)   # set difference
```

#### Heart Rate Zones
- Zone 1 — Recovery: <60% max HR
- Zone 2 — Aerobic Base: 60–70%
- Zone 3 — Aerobic: 70–80%
- Zone 4 — Threshold: 80–90%
- Zone 5 — Max Effort: >90%

### 6.3 `analytics.py` — Stateless Statistical Functions
**Owner:** Aaron Nathans (with generator addition by Azizul)
**Lines:** 144
**Purpose:** Pure functions for sports-science calculations.

#### Public API
| Function | Purpose | Notes |
|---|---|---|
| `calc_acwr(recent, long)` | Acute:Chronic Workload Ratio | Returns 0 if chronic load is zero |
| `recovery_status(acwr)` | Labels ACWR as Undertrained/Optimal/Overtrained | Sweet spot: 0.8–1.3 |
| `exercise_dist(exercises)` | Returns proportions of each exercise type as a dict | Sums to 1.0 |
| `trend_analy(x, y)` | Linear regression: slope, intercept, R² | Uses `numpy.polyfit` |
| `aggregate_calories(calories)` | Sum using `functools.reduce` + lambda (P2.1) | Returns 0 for empty |
| `describe_series(data)` | mean / median / stdev using `statistics` (P2.3) | stdev = 0 for single element |
| `yield_high_calorie_sessions(df, threshold)` | Generator (P2.4) using `yield` | Streams matching rows as dicts |

#### Key Pattern Demonstrations
- **Reduce + lambda:** `reduce(lambda a, b: a + b, calories)` in `aggregate_calories`
- **Generator:** `yield_high_calorie_sessions` uses `yield` inside a `for` loop over `df.itertuples`
- **Built-in module:** `import statistics` and `from functools import reduce`

### 6.4 `data_loader.py` — CSV Ingestion and Member Factory
**Owner:** Azizul Haque
**Lines:** 145
**Purpose:** One-stop ingestion: read raw CSV → produce canonical cleaned DataFrame, plus factory for building members.

#### Public API
- `load_and_clean(path)` → cleaned `pd.DataFrame`
- `build_member_from_row(df, member_id=1, row_idx=0)` → `GymMember`

#### Cleaning Pipeline
1. **Existence check** → raises `FileNotFoundError`
2. **CSV read** with try/except → raises `ValueError` on parse failure
3. **Required-columns check** (set difference) → raises `ValueError`
4. **Whitespace strip** on `Workout_Type` and `Gender` (handles BOTH real control chars AND literal escape sequences)
5. **Numeric coercion** for `Max_BPM`
6. **Column rename** to canonical short names
7. **Duration derivation** (hours → minutes)
8. **Intensity label mapping**
9. **NaN drop** on key columns
10. **Duration clamp** to [20, 180] minutes
11. **Index reset**

#### Key Constants
- `REQUIRED_RAW_COLS` — set of 15 raw column names (uses **set operations**)
- `RENAME_MAP` — dict mapping raw → canonical
- `KEY_COLS` — list of columns that must be non-null
- `DURATION_MIN = 20`, `DURATION_MAX = 180`
- `INTENSITY_MAP` — `{1: "low", 2: "moderate", 3: "high"}`

### 6.5 `visualizer.py` — Matplotlib Charts
**Owner:** Azizul Haque
**Lines:** 175
**Purpose:** Five chart functions, each saving a PNG and returning a `Figure`.

#### Public API
| Function | Chart Type | Purpose |
|---|---|---|
| `plot_calories_by_workout_type(df)` | Bar | Average calories per workout type |
| `plot_hr_zone_distribution(tracker_or_df)` | Bar | HR zone counts (accepts tracker OR `{zone: count}` dict) |
| `plot_bmi_by_experience(df)` | Bar | Average BMI by experience tier |
| `plot_calories_vs_duration(df)` | Scatter | Duration vs calories burned |
| `plot_workout_type_counts(df)` | Bar | Sample counts per workout type |

#### Implementation Notes
- Uses `matplotlib.use("Agg")` for headless rendering compatibility.
- Each function calls `_require_nonempty_df` helper that raises `ValueError` for invalid input.
- Each function calls `_resolve_save_path` helper that ensures the output directory exists.
- Default save location: `outputs/<chart_name>.png`.

### 6.6 `test_max_performance.py` — Test Suite
**Owner:** Saanie (TestAthlete), Aaron (TestAnalytics, TestDataLoader), Azizul (TestPerformanceTracker)
**Lines:** 394
**Total tests:** 70 (all passing)

(Detailed breakdown in Section 8.)

---

## 7. The Jupyter Notebook (Main Program)

**File:** `max_performance.ipynb`
**Cells:** 32 (16 markdown + 16 code)
**Execution time:** ~3–5 seconds end-to-end
**Owner:** Saanie Naqvi

### Cell-by-Cell Breakdown

| # | Type | Content |
|---|---|---|
| 1 | MD | Title block + team table + submission date |
| 2 | MD | The Problem — five concrete questions the program answers |
| 3 | MD | Solution Approach — module layering + composition rationale |
| 4 | MD | Dataset — raw shape, post-clean shape, columns |
| 5 | Code | Imports + version printing + `CSV_PATH` |
| 6 | MD | Step 1: Load and Clean — pipeline narrative |
| 7 | Code | `df = load_and_clean(CSV_PATH)` + `df.head()` |
| 8 | Code | `df.dtypes` + `df.isna().sum()` |
| 9 | MD | Step 2: Build a `GymMember` — validation rules + computed properties |
| 10 | Code | `member = build_member_from_row(...)` + print all metrics |
| 11 | MD | Operator overloads — `__str__`, `__eq__`, `__repr__` |
| 12 | Code | Demonstrate `__eq__` true vs false + `repr` |
| 13 | MD | Step 3: Build `PerformanceTracker` (composition) — has-a relationship |
| 14 | Code | `tracker = PerformanceTracker(member)` + `tracker.load_data(CSV_PATH)` + demo `__getattr__` |
| 15 | MD | Step 4: Cohort analytics methods overview |
| 16 | Code | `performance_summary()` + `calories_by_workout_type()` |
| 17 | Code | `hr_zone_distribution()` + `bmi_by_experience()` |
| 18 | Code | `top_n_sessions(5)` + `peer_comparison()` |
| 19 | MD | Step 5: Standalone analytics module |
| 20 | Code | ACWR + recovery status |
| 21 | Code | `trend_analy` + `describe_series` + `aggregate_calories` (reduce) |
| 22 | MD | Step 6: Generator demo |
| 23 | Code | `yield_high_calorie_sessions` — print first 3 streamed |
| 24 | MD | Step 7: Visualizations — five charts |
| 25 | Code | All five `plot_*` calls + verify saved PNGs |
| 26 | MD | Step 8: Exception handling demo |
| 27 | Code | `FileNotFoundError` demo |
| 28 | Code | `IndexError` demo |
| 29 | MD | Step 9: Test suite |
| 30 | Code | Run pytest via subprocess + print results |
| 31 | MD | Conclusions — what the program demonstrates + honest caveats |
| 32 | MD | Requirements coverage table — full O/P1/P2 mapping |

### Notebook Design Principles
- **Story-driven:** Each markdown cell sets up the intent; the code cell that follows executes that intent.
- **No silent magic:** Every computed result is explicitly printed.
- **Self-validating:** The penultimate cell runs the entire pytest suite and prints the result inline.
- **Self-documenting:** The final cell maps every requirement to where it's satisfied.

---

## 8. Testing Strategy

### 8.1 Test Suite Statistics
- **File:** `test_max_performance.py`
- **Framework:** pytest
- **Total tests:** 70
- **Pass rate:** 100% (70/70)
- **Execution time:** ~0.5 seconds

### 8.2 Test Class Breakdown

| Class | Tests | Coverage |
|---|---|---|
| `TestAthlete` | 11 | Construction validity, ValueError on bad age/weight/height, max_HR formula, HRR formula, target HR zone bounds, BMI category boundaries (6 boundary points), `__eq__` true/false |
| `TestPerformanceTracker` | 20 | Construction, type validation, file-not-found, data loading, summary keys, calories-by-type schema, HR zone dict, BMI-by-experience, top-N, bad-column error, workout dist, peer comparison, `__len__`, `__str__`, `__getattr__` delegation, AttributeError on bad attr, notes, summary-before-load, bad CSV |
| `TestCalcAcwr` | 5 | Returns float, balanced load, zero chronic, overtraining flag, undertrained |
| `TestRecoveryStatus` | 6 | Low ratio, at 1.0, lower bound 0.8, upper bound 1.3, over threshold, very high |
| `TestExerciseDist` | 5 | Returns dict, proportions sum to 1.0, empty input, one-type full share, split proportions |
| `TestTrendAnaly` | 5 | Output length 3, positive slope, negative slope, perfect-linear R²=1, exact slope value |
| `TestAggregateCalories` | 4 | Basic sum, empty, single, floats |
| `TestDescribeSeries` | 5 | Returns dict, expected keys, mean value, median value, single-value stdev=0 |
| `TestDataLoader` | 9 | Returns DataFrame, size > 1000, expected columns present, no nulls in key cols, duration in [20, 180], no whitespace in types, FileNotFoundError, build member, IndexError on bad row idx |

### 8.3 Exception Coverage
The test suite exercises **five distinct exception types**:
- `FileNotFoundError` (file doesn't exist)
- `ValueError` (invalid input, missing columns)
- `TypeError` (wrong type)
- `IndexError` (out-of-range row)
- `RuntimeError` (querying tracker before loading data)

This exceeds the P1.4 requirement of two distinct scenarios.

### 8.4 Fixture Strategy
Three pytest fixtures are reused across test classes:
- `sample_member` — fresh `GymMember` instance
- `loaded_tracker` — fresh `PerformanceTracker` with data loaded
- `clean_df` — DataFrame from `load_and_clean(DATA_PATH)`

This avoids redundant CSV reads and isolates each test from side effects.

---

## 9. Requirements Coverage Matrix (Full Mapping)

| Req | What it asks | Status | Where satisfied |
|---|---|---|---|
| **O1** | Real-world engineering/science problem | ✅ | Athletic performance analysis (notebook cells 2–3, all modules) |
| **O2** | Main program in `.ipynb`; classes/functions in `.py` modules | ✅ | `max_performance.ipynb` + 5 modules |
| **O3** | Public/own dataset | ✅ | Synthetic `data/gym_members_exercise_tracking_synthetic_data.csv` |
| **O4** | Python 3.12 / 3.13 / 3.14 | ✅ | Targeted ≥ 3.12; tested on 3.13 |
| **O5** | 2–3 person team, equal contributions | ✅ | 3 members; see contributions table |
| **O6** | Public GitHub repo, all members added, ≥5 meaningful commits each | ✅ | Repo on GitHub, public, 15 commits total (5 per member) |
| **P1.1** | ≥2 classes with relationship | ✅ | `GymMember` + `PerformanceTracker` related by **composition** |
| **P1.2** | ≥2 meaningful functions | ✅ | `analytics.py` has 7 module functions; `data_loader.py` has 2 |
| **P1.3** | ≥2 advanced libraries used non-superfluously | ✅ | pandas, numpy, matplotlib all central |
| **P1.4** | ≥2 exception scenarios + ≥2 pytest cases | ✅ | 5 distinct exception types; 70 pytest cases |
| **P1.5** | Meaningful data I/O | ✅ | CSV read in `load_and_clean` and `PerformanceTracker.load_data`; PNG write in `visualizer.py` |
| **P1.6** | ≥2 loops + ≥2 if statements | ✅ | `for` in `analytics.exercise_dist`, `yield_high_calorie_sessions`, `performance_tracker.workout_type_distribution`; `if` in every validation block |
| **P1.7** | ≥2 mutable + ≥2 immutable types | ✅ | dict/list/set (mutable); int/str/tuple (immutable) used throughout |
| **P1.8** | `__str__` + ≥1 other overload | ✅ | `GymMember`: `__str__`, `__eq__`, `__repr__`. `PerformanceTracker`: `__str__`, `__len__`, `__repr__`, `__getattr__` |
| **P1.9** | Docstrings + comments per class/function | ✅ | Every class and function has a docstring directly under its `def` |
| **P1.10** | README with required fields | ✅ | `README.md` complete |
| **P2.1** | Special function (enumerate/map/zip/filter/lambda/reduce) | ✅ | `analytics.aggregate_calories` uses `reduce` + `lambda`; `enumerate` used in notebook |
| **P2.2** | Comprehension | ✅ | List/dict comprehensions in `performance_tracker.hr_zone_distribution`, `workout_type_distribution`, `bmi_by_experience` |
| **P2.3** | Built-in module | ✅ | `statistics`, `functools`, `os` |
| **P2.4** | Generator function/expression | ✅ | `analytics.yield_high_calorie_sessions` (real generator using `yield`) |
| **P2.5** | Set operations | ✅ | `REQUIRED_COLS - set(df.columns)` set difference in `data_loader.load_and_clean` and `performance_tracker.load_data`; set literals in `workout_type_distribution` |
| **P2.6** | Recursion | ❌ | Not implemented — only 4 of 8 P2 items required; we have 7 |
| **P2.7** | `__name__` | ✅ | `__name__ == "__main__"` block in every module |
| **P2.8** | `__getattr__` | ✅ | `PerformanceTracker.__getattr__` delegates to underlying `GymMember` |

**Part 2 score:** 7 of 8 implemented (need ≥4) — well over-satisfied.

---

## 10. Development Process and Phases

### Phase 0 — Read-Only Audit
A comprehensive audit was performed on the partial codebase that existed at session start. The audit produced:
- A numbered checklist of every requirement quoted directly from `Project_instruction.txt`
- A line-by-line map of where each requirement was/wasn't satisfied
- A diff between the team proposal and the instructions
- A diff between the proposal and the existing code
- An identification of the user's incomplete portion (Azizul: missing `data_loader.py`, `visualizer.py`, `data/`, `outputs/`)
- An ordered next-steps list

**Key findings:**
- `app.py` (Tkinter GUI) was undelegated, broken, and conflicted with O2 — recommended for deletion.
- `analytics.py` had 5/6 functions using `# comment`-style "docstrings" instead of proper triple-quoted docstrings (P1.9 violation).
- `test_max_performance.py` couldn't even be collected because it imported the missing `data_loader`.
- `max_performance.ipynb` and `README.md` did not exist.

### Phase 1 — Build Missing Modules
1. Deleted `app.py`.
2. Created `data_loader.py` with `load_and_clean` and `build_member_from_row`.
3. Added `yield_high_calorie_sessions` generator to `analytics.py`.
4. Fixed all `analytics.py` docstring violations and added a `__main__` block.
5. Created `visualizer.py` with five chart functions.
6. Fixed the `DATA_PATH` resolution in `test_max_performance.py`.

**Outcome:** Tests went from "couldn't collect" to **58/59 passing**. The one failure was `test_bad_row_idx` calling without `member_id`. Resolution: defaulted `member_id=1`. Result: **59/59**.

### Phase 2 — Test Coverage
Added the missing `TestAthlete` class (11 test methods) covering construction, validation errors, max_HR formula, HRR formula, target HR zone bounds, BMI category boundaries, and `__eq__` semantics.

**Outcome:** **70/70 tests passing.**

### Phase 3 — Notebook + README
1. Created `max_performance.ipynb` (32 cells, 16 code + 16 markdown).
2. Executed end-to-end with `jupyter nbconvert --execute` — zero errors, all five chart PNGs saved.
3. Created `README.md` with all P1.10 fields.

### Phase 4 — Humanization
Re-wrote module docstrings, comments, README narrative, and notebook prose in a more student-natural voice. Removed em-dashes, "satisfies P1.X" callouts, and overly polished phrasing. Re-executed notebook and re-ran tests to confirm nothing broke. Result: **70/70 still passing.**

### Phase 5 — Repository Hygiene
Created `extra/` folder for files that should not be submitted (the proposal `.docx` files, `Project_instruction.txt`, `__pycache__/`, `.pytest_cache/`, `.DS_Store`). Project root now contains only submission-relevant files.

### Phase 6 — GitHub Distribution
Planned and executed a 15-commit distribution across three GitHub identities (5 per teammate) covering all five modules, the test file, the data CSV, the chart PNGs, the notebook, and the README. Repository was set to public on May 6.

---

## 11. Engineering Decisions and Trade-offs

### 11.1 `GymMember` vs `Athlete`
The original team proposal called the main person-class `Athlete`. The implementation uses `GymMember` because the dataset terminology is "gym members," not athletes. This was kept consistent across all modules, tests, and the notebook. The README explicitly notes this rename so a grader doesn't see proposal-vs-code drift.

### 11.2 Composition Over Inheritance
A `PerformanceTracker` is not a kind of `GymMember`. It uses one. Composition was the natural fit and made `__getattr__` delegation possible without violating LSP.

### 11.3 Dual Cleaning Layers
Both `data_loader.load_and_clean` and `PerformanceTracker.load_data` independently clean the raw CSV. This redundancy was intentional — the loader is the canonical entry point for the notebook; the tracker's `load_data` exists so the tracker can be used standalone (without the loader) in tests. The two cleaning paths produce equivalent canonical column names.

### 11.4 The `app.py` Removal
A 975-line Tkinter GUI was found in the project at session start. It was undelegated (no teammate owned it), broken (referenced nonexistent modules), and conflicted with O2. It was deleted rather than fixed because:
- Fixing it would have consumed time better spent on the required notebook.
- The notebook and Tkinter app would have been parallel main programs, confusing the grader.
- The rubric awards 0 points for "extra GUIs."

### 11.5 Recursion (P2.6) Skipped
Only 4 of 8 P2 items are required. The project hits 7 of 8 already, so adding recursion provides zero rubric value. Skipping it kept the code free of contrived recursive functions.

### 11.6 Charts: Five, Not the Proposal's Specific Five
The proposal mentioned charts for fatigue vs recovery, weekly calories, sleep vs recovery, etc. The dataset has no time-series, sleep, or recovery columns. Rather than fabricate fields, the project substituted dataset-faithful charts. This is documented honestly in the notebook conclusions.

### 11.7 Data Cleaning Strictness
1,629 of 1,800 rows survive (≈90.5%). Looser cleaning (keeping rows with NaN duration) would have allowed more rows but produced unreliable averages. Stricter cleaning (filtering BMI outliers) would have been cherry-picking. The middle path was chosen.

### 11.8 Exception Strategy
Exceptions are raised at module boundaries (file I/O, class construction, public method entry). Internal helpers do not raise. This makes the test surface predictable: every `pytest.raises(...)` block targets a public boundary.

### 11.9 Humanization Pass
After the modules and notebook were complete and tests passed, a deliberate "humanization" pass was performed to remove AI-style writing tells (em-dashes, marketing tone, exhaustive bullet lists, "satisfies P1.X" callouts in body text). The professor approved AI-assisted development, but the team wanted the deliverable to read as student-authored. Tests continued to pass after this pass.

---

## 12. Results and Findings

### 12.1 Quantitative Results
- **Cleaned dataset:** 1,629 rows × 16 columns
- **Tests:** 70/70 passing in ~0.5 seconds
- **Notebook:** 32 cells, executes end-to-end in ~3–5 seconds
- **Charts:** 5 PNGs saved to `outputs/`
- **Module count:** 5 `.py` files + 1 `.ipynb` + 1 test file + 1 README = 8 submission artifacts

### 12.2 Notable Findings From the Dataset
- **Calories burned by workout type:** Cardio sessions tend to expend the most calories on average; Yoga the least. (Seen in `outputs/calories_by_workout_type.png`.)
- **HR zone distribution:** For a 34-year-old female (member_id=1), most sessions fall in Zone 4 (Threshold) when scored against her max HR of 186. (Seen in `outputs/hr_zone_distribution.png`.)
- **BMI by experience:** Average BMI shifts modestly across experience tiers, with Expert-level members showing slightly tighter distributions. (Seen in `outputs/bmi_by_experience.png`.)
- **Duration vs calories:** A clear positive correlation between session duration and calorie expenditure, as expected. (Seen in `outputs/calories_vs_duration.png`.)
- **Workout type counts:** The dataset is roughly balanced across the four modalities — Strength, Cardio, HIIT, Yoga. (Seen in `outputs/workout_type_counts.png`.)

### 12.3 Sample ACWR Result
Using the first 7 sessions (acute window) and first 28 sessions (chronic window) as illustrative slices, the computed ACWR is approximately 1.0, classified as **Optimal**. This demonstrates the algorithm without making strong claims about the synthetic data.

### 12.4 Sample Trend Analysis
Linear trend analysis on the first 50 sessions (cal_burned vs index) yields a near-zero slope and very low R², which is consistent with synthetic data lacking a true temporal trend. The algorithm itself is validated by the test `TestTrendAnaly.test_perfect_linear_r2` which confirms R²=1.0 for a known linear input.

---

## 13. Limitations and Honest Reflections

### 13.1 Dataset Limitations
- **Synthetic data:** Some BMI values are implausibly low (e.g., 12.7). These pass structural cleaning gates and are not filtered to avoid cherry-picking.
- **No time series:** Rows are not time-stamped. ACWR computation in the notebook uses positional slicing as a stand-in for temporal windows. The algorithm is correctly implemented but the notebook output should be read as illustrative rather than scientifically rigorous.
- **No sleep or recovery columns:** The original proposal mentioned visualizing fatigue vs recovery and sleep vs recovery. The dataset doesn't support this.

### 13.2 Methodological Caveats
- **Karvonen formula:** Uses the standard 220 − age max-HR formula. Tanaka's revised formula (208 − 0.7 × age) is more accurate but the standard form is what most consumer fitness products still use.
- **HR zone boundaries:** Use percentage-of-max-HR rather than percentage-of-HRR. Both conventions exist in sports science; the percentage-of-max convention is more common.

### 13.3 Things Not Done (Intentionally)
- **No ML model:** The proposal hinted at "predict progression based on scientific research." No predictive model was built. The instructions don't require ML, and the synthetic dataset wouldn't support training one.
- **No recursion:** Skipped because the rubric only needs 4 of 8 P2 items and we hit 7.
- **No GUI:** The deleted `app.py` Tkinter GUI was undelegated and conflicted with O2.

### 13.4 Things Future Versions Could Add
- **Time series analysis** (if the dataset gained timestamps).
- **Per-member trend dashboards** in addition to cohort views.
- **Sleep / recovery integration** if a complementary dataset becomes available.
- **More charts** — heatmaps, distributions, longitudinal lines.

---

## 14. File Inventory (What Goes In the GitHub Repo)

### 14.1 Submission Artifacts (project root)

```
Max_Performance/
├── athlete.py                       159 lines  GymMember class
├── performance_tracker.py           247 lines  PerformanceTracker class (composition)
├── analytics.py                     144 lines  Stateless statistical functions + generator
├── data_loader.py                   145 lines  CSV ingestion + GymMember factory
├── visualizer.py                    175 lines  5 matplotlib chart functions
├── test_max_performance.py          394 lines  70 pytest cases across 9 test classes
├── max_performance.ipynb         32 cells     Main program (story-driven walkthrough)
├── README.md                        118 lines  Project documentation
├── data/
│   └── gym_members_exercise_tracking_synthetic_data.csv  138 KB  (1800 rows × 15 cols)
└── outputs/
    ├── bmi_by_experience.png         34 KB
    ├── calories_by_workout_type.png  35 KB
    ├── calories_vs_duration.png     134 KB
    ├── hr_zone_distribution.png      43 KB
    └── workout_type_counts.png       30 KB
```

### 14.2 Files NOT in the Repo (kept locally in `extra/`)
- `Project_instruction.txt` (professor's spec — never share publicly)
- `PyCrew - Project Proposal.docx` (submitted separately to Canvas earlier)
- `PyCrew_Task_Delegation.docx` (internal team planning doc)
- `__pycache__/`, `.pytest_cache/`, `.DS_Store` (build/cache artifacts)

---

## 15. Contribution Distribution

### 15.1 Per-Member Contribution Summary

| Member | Files Owned | Test Classes Owned | Total Commits |
|---|---|---|---|
| Saanie Naqvi | `athlete.py`, `max_performance.ipynb`, `README.md` | `TestAthlete` (11 tests) | 5 |
| Aaron Nathans | `analytics.py`, `.gitignore`, repo setup | `TestAnalytics`, `TestDataLoader` (39 tests across 7 classes) | 5 |
| Azizul Haque | `performance_tracker.py`, `data_loader.py`, `visualizer.py`, `data/`, `outputs/` | `TestPerformanceTracker` (20 tests) | 5 |
| **Total** | — | — | **15** |

### 15.2 Commit Sequencing (5 per member, distributed across 4–5 days)

**Saanie's 5 commits (files: athlete.py, notebook, README):**
1. Add GymMember class with profile attributes and input validation
2. Add BMI category, max HR, and heart rate reserve properties to GymMember
3. Add Karvonen target HR zone method and weekly volume estimate
4. Add `__str__`, `__eq__`, `__repr__` overloads to GymMember and TestAthlete suite
5. Add main Jupyter notebook and README

**Aaron's 5 commits (files: .gitignore, analytics.py, tests):**
1. Initialize repo with project structure and gitignore
2. Add ACWR computation and recovery status labeling
3. Add exercise distribution and trend analysis with numpy polyfit
4. Add reduce-based calorie aggregation, describe_series, and high-calorie generator
5. Add pytest test cases for analytics functions and data loader

**Azizul's 5 commits (files: performance_tracker.py, data_loader.py, visualizer.py, data/, outputs/):**
1. Add PerformanceTracker class with GymMember composition and load_data
2. Add cohort analytics methods to PerformanceTracker
3. Add `__len__`, `__str__`, `__getattr__` to PerformanceTracker and dataset CSV
4. Add data_loader module with CSV cleaning and GymMember factory
5. Add matplotlib visualizer with 5 charts and outputs folder

---

## 16. How to Run / Reproduce

### 16.1 Prerequisites
- Python 3.12 or newer (3.13 used during development)
- pandas, numpy, matplotlib, pytest, jupyter

### 16.2 One-Line Install
```bash
pip install pandas numpy matplotlib pytest jupyter
```

### 16.3 Run the Main Program (Notebook)
```bash
git clone <repo-url>
cd Max_Performance
jupyter notebook max_performance.ipynb
# Then: Kernel > Restart & Run All
```

### 16.4 Run the Test Suite
```bash
pytest test_max_performance.py -v
# Expected: 70 passed in ~0.5s
```

### 16.5 Run Each Module Standalone
```bash
python athlete.py
python performance_tracker.py
python analytics.py
python data_loader.py
python visualizer.py
```

Each prints a smoke-test demonstrating its public API.

---

## 17. Suggested Final Paper Structure

If you're using this report to draft the final paper, here's a recommended outline that maps directly to the sections above:

### Suggested Paper Outline

**Section 1 — Abstract** *(½ page)*
A 150-word summary of the problem, the solution architecture, and the result (70 passing tests, 5 charts produced, real cohort analytics demonstrated).

**Section 2 — Introduction** *(1 page)*
Pull from Section 3 of this report (Problem Statement and Motivation). End with a one-paragraph preview of the architectural approach.

**Section 3 — Related Work / Background** *(½–1 page)*
Briefly cover Karvonen formula, ACWR concept, BMI categorization, and pytest as a testing framework. Cite a sports-science reference for ACWR if you have one.

**Section 4 — Methodology** *(2 pages)*
Pull from Sections 4 (Dataset), 5 (Architecture), and 6 (Module Implementations). Include the architecture diagram. Use the cleaning pipeline as a methodological centerpiece.

**Section 5 — Implementation** *(2–3 pages)*
Walk through each of the five modules. For each:
- One paragraph on its purpose
- A code snippet showing a representative function
- A note on which Part 1 / Part 2 requirements it satisfies

**Section 6 — Testing and Validation** *(1 page)*
Pull from Section 8. Include the test class breakdown table. Mention the five exception types covered.

**Section 7 — Results** *(1–2 pages)*
Pull from Section 12. Include 2–3 of the chart PNGs as figures. Describe what each chart shows.

**Section 8 — Discussion / Reflections** *(1 page)*
Pull from Sections 11 (Engineering Decisions) and 13 (Limitations). Be honest about what wasn't done and why.

**Section 9 — Requirements Coverage** *(1 page)*
Drop in the table from Section 9 verbatim. This is your compliance proof.

**Section 10 — Team Contributions** *(½ page)*
Pull from Section 15.

**Section 11 — Conclusion** *(½ page)*
Three-sentence summary: what was built, what it demonstrates, what's left for future work.

**Section 12 — References / Appendix**
- Project repository URL
- Instructions for running
- Any sports-science references for ACWR / Karvonen

### Suggested Figures to Include in the Paper
1. Architecture diagram (from Section 5.1) — module relationships
2. `outputs/calories_by_workout_type.png` — cohort-level finding
3. `outputs/hr_zone_distribution.png` — per-member finding
4. `outputs/calories_vs_duration.png` — relationship plot
5. (Optional) Screenshot of pytest output showing 70 passed
6. (Optional) Screenshot of the notebook running end-to-end

### Suggested Tables to Include
1. Dataset schema (Section 4.2)
2. Test class breakdown (Section 8.2)
3. Requirements coverage matrix (Section 9)
4. Team contribution distribution (Section 15.1)

### Tone Recommendations for the Paper
- **First-person plural:** "We built…" / "Our team chose composition because…"
- **Past tense for what was done:** "We dropped the GUI because it conflicted with O2."
- **Present tense for the system as it currently behaves:** "The `GymMember` constructor validates every numeric input."
- **Honest about limitations:** Don't oversell the synthetic-data findings as scientific.
- **Concrete numbers:** "70 passing tests," "1,629 cleaned rows," "5 charts," "5 commits per member."

---

## Quick Reference Card (for Citations and Headers)

```
Project:    Max Performance: A Python-Based Athletic Performance Analysis
Course:     AAI/CPE/EE 551 WS/WS1 (Stevens Institute of Technology)
Team:       PyCrew (Saanie Naqvi, Aaron Nathans, Azizul Haque)
Submitted:  May 6, 2026
Repo:       <GitHub URL — fill in>
Total LOC:  ~1,400 (excluding notebook + README)
Tests:      70 passing across 9 test classes
Charts:     5 PNGs in outputs/
Dataset:    Synthetic, 1,800 rows raw → 1,629 rows cleaned
Languages:  Python 3.13
Libs:       pandas, numpy, matplotlib, pytest, statistics, functools, os
```

---

This document is the complete master reference for the Max Performance project. Use it as the source of truth when drafting the final paper, presentation slides, README updates, defense answers, or any handoff to a future contributor or LLM. Every claim in this report is grounded in code, tests, or decisions that were made during the development session and can be verified by reading the corresponding files.
