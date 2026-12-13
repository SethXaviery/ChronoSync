# ChronoSync

[![PyPI version](https://img.shields.io/pypi/v/chronosync.svg)](https://pypi.org/project/chronosync/)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-zero%20(stdlib%20only)-brightgreen.svg)](#installation)

**ChronoSync** is a modular, zero-dependency Python scheduling library built using core Object-Oriented Programming (OOP) principles. It enables users and developers to create, edit, and cancel schedules, expand daily/weekly/monthly recurring series with month-end clamping, detect overlapping time intervals, search and filter records, render formatted ASCII tables, and persist schedules to JSON or CSV files.

---

## Table of Contents

- [Key Features](#key-features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Core Modules & API Reference](#core-modules--api-reference)
- [OOP Design & Architecture](#oop-design--architecture)
- [UML Class Diagram](#uml-class-diagram)
- [Project Structure](#project-structure)
- [Running Demos & Unit Tests](#running-demos--unit-tests)
- [Sample Output](#sample-output)
- [Group Information](#group-information)

---

## Key Features

- **Schedule Lifecycle Management (`Schedule` & `ScheduleManager`)** — Create, inspect, edit, cancel, and delete events with strict validation on IDs, non-empty titles, and `start_date < end_date` intervals.
- **Automatic Conflict Detection (`ConflictDetector`)** — Prevents double-booking using half-open interval intersection (`start1 < end2 and start2 < end1`), allowing back-to-back events (`10:00–11:00` and `11:00–12:00`), ignoring `CANCELLED` events, and rolling back conflicting updates atomically.
- **Recurring Event Expansion (`RecurringSchedule`)** — Repeats events `DAILY`, `WEEKLY`, or `MONTHLY` at custom intervals up to an end date, automatically clamping month-end dates (e.g., `Jan 31` $\rightarrow$ `Feb 28` $\rightarrow$ `Mar 31`).
- **Search & Multi-Criteria Filtering (`ScheduleSearch`)** — Query events by calendar date, case-insensitive category, `ScheduleStatus`, or title/description keywords.
- **Dual-Format Persistence (`ScheduleStorage`)** — Serialize and reconstruct both standard `Schedule` and `RecurringSchedule` objects seamlessly in **JSON** or **CSV** formats.
- **CLI Formatting & Date Helpers (`scheduling/utils/`)** — Render aligned ASCII schedule tables (`format_schedule_table`) and single-line summaries (`format_schedule_summary`) with zero external dependencies.

---

## Installation

### Option 1: Install from PyPI (Recommended)

```bash
pip install chronosync
```

In a **Jupyter Notebook**:

```python
%pip install chronosync
```

### Option 2: Install from Source (Development Mode)

```bash
git clone https://github.com/SethXaviery/ChronoSync.git
cd ChronoSync
pip install -e ".[dev]"
```

---

## Quick Start

```python
from datetime import date, datetime
from scheduling import (
    RecurrenceType,
    RecurringSchedule,
    Schedule,
    ScheduleManager,
    ScheduleStatus,
    ScheduleStorage,
)

# 1. Initialize manager with JSON persistence
storage = ScheduleStorage("my_schedules.json", file_format="json")
manager = ScheduleManager(storage=storage)

# 2. Create and add schedules
meeting = Schedule.create_schedule(
    schedule_id=1,
    title="Group 4 Sprint Sync",
    description="Review Phase 3 unit tests and documentation.",
    start_date=datetime(2026, 12, 10, 9, 0),
    end_date=datetime(2026, 12, 10, 10, 0),
    category="Academic",
)
workshop = Schedule.create_schedule(
    schedule_id=2,
    title="Database Indexing Lab",
    description="B-tree and hash index benchmarks.",
    start_date=datetime(2026, 12, 10, 10, 0),  # Back-to-back (no conflict!)
    end_date=datetime(2026, 12, 10, 11, 30),
    category="Academic",
)

manager.add_schedule(meeting)
manager.add_schedule(workshop)

# 3. Expand a weekly recurring series
standup = RecurringSchedule(
    schedule_id=5,
    title="Weekly Check-In",
    description="15-minute team standup.",
    start_date=datetime(2026, 12, 11, 15, 0),
    end_date=datetime(2026, 12, 11, 15, 15),
    recurrence_type=RecurrenceType.WEEKLY,
    recurrence_interval=1,
    recurrence_end_date=date(2026, 12, 25),
    category="Work",
)
manager.add_recurring_series(standup)

# 4. Query, render ASCII table, and save
print(manager.render_table())
print("Dec 10 Events:", len(manager.search_by_date(date(2026, 12, 10))))
manager.save_to_storage()
```

---

## Core Modules & API Reference

### 1. Core Event Entity (`scheduling/schedule.py`)

Represents a single scheduled event with encapsulated attributes, properties (`duration`, `is_active`), and dictionary serialization.

| Method / Property | Description |
| :--- | :--- |
| `Schedule.create_schedule(...)` | Factory method creating a validated `SCHEDULED` event |
| `edit_schedule(...)` | Updates title, description, category, or timestamps with range validation |
| `cancel_schedule()` | Transitions the schedule's status to `ScheduleStatus.CANCELLED` |
| `summary()` | Returns a formatted single-line summary string |
| `to_dict()` / `from_dict(data)` | Serializes and reconstructs `Schedule` and `RecurringSchedule` instances |

### 2. Recurring Schedules (`scheduling/recurring_schedule.py`)

Subclasses `Schedule` to support repeating patterns (`DAILY`, `WEEKLY`, `MONTHLY`).

| Method / Property | Description |
| :--- | :--- |
| `set_recurrence(type, interval, end_date)` | Validates and updates recurrence frequency, step interval, and cutoff date |
| `generate_recurrence()` | Expands the rule into concrete chronological `Schedule` occurrences |

### 3. Schedule Coordinator (`scheduling/schedule_manager.py`)

Central façade orchestrating storage, conflict checking, recurrence expansion, and search queries.

| Method | Description |
| :--- | :--- |
| `add_schedule(schedule, allow_conflicts=False)` | Registers a schedule after checking duplicate IDs and time overlaps |
| `add_recurring_series(recurring, ...)` | Expands a `RecurringSchedule` and registers all generated occurrences |
| `update_schedule(schedule_id, ...)` | Updates an event and automatically rolls back changes if a conflict occurs |
| `cancel_schedule(schedule_id)` / `delete_schedule(id)` | Marks an event `CANCELLED` or removes it from the collection |
| `get_schedule(id)` / `get_schedules(sort_by_start=False)` | Retrieves a single schedule or shallow copy of all managed schedules |
| `render_table(sort_by_start=True)` | Renders all managed schedules as an aligned ASCII table |

### 4. Conflict Detection (`scheduling/conflict_detector.py`)

| Method | Description |
| :--- | :--- |
| `detect_overlap(schedule1, schedule2)` | Returns `True` if two active (`SCHEDULED`) intervals intersect |
| `check_conflict(schedule, existing_schedules)` | Returns all conflicting schedules (excluding matching `schedule_id`) |
| `has_conflict(schedule, existing_schedules)` | Boolean helper returning `True` if at least one conflict exists |

### 5. Search & Filtering (`scheduling/schedule_search.py`)

| Method | Description |
| :--- | :--- |
| `search_by_date(target_date, schedules)` | Finds all events whose span includes `target_date` |
| `filter_by_category(category, schedules)` | Performs case-insensitive category filtering |
| `filter_by_status(status, schedules)` | Filters by `ScheduleStatus.SCHEDULED` or `ScheduleStatus.CANCELLED` |
| `search_by_keyword(keyword, schedules)` | Searches titles and descriptions case-insensitively |

### 6. Persistence & Enumerations (`schedule_storage.py`, `enums/`, `utils/`)

| Component | Key Methods / Values |
| :--- | :--- |
| `ScheduleStorage` | `save_data(schedules)`, `load_data()` (auto-infers `.json` or `.csv` format) |
| `RecurrenceType` | `DAILY`, `WEEKLY`, `MONTHLY` + `.from_str(value)` parser |
| `ScheduleStatus` | `SCHEDULED`, `CANCELLED` + `.from_str(value)` parser |
| `scheduling.utils` | `intervals_overlap()`, `add_months()`, `format_schedule_table()`, `format_schedule_summary()` |

---

## OOP Design & Architecture

| OOP Principle | Implementation in ChronoSync |
| :--- | :--- |
| **Encapsulation** | Internal attributes (`_schedule_id`, `_start_date`, `_end_date`, `_status`, `_schedules`) are protected behind read-only `@property` accessors, validated mutators, and shallow list copies. |
| **Inheritance** | `RecurringSchedule` inherits from `Schedule` via `super().__init__()`, reusing date validation, properties, and cancellation behavior while adding recurrence rules. |
| **Polymorphism** | `RecurringSchedule` overrides `to_dict()` and `__repr__()` while expanding into standard `Schedule` instances that `ScheduleManager` processes uniformly. |
| **Composition & Aggregation** | `ScheduleManager` composes `ConflictDetector` and `ScheduleSearch` and aggregates `Schedule` instances alongside an optional `ScheduleStorage` backend. |
| **Enumerations & Type Safety** | `RecurrenceType` and `ScheduleStatus` enforce valid domain states, backed by Google-style docstrings and full Python type annotations. |

---

## UML Class Diagram

```mermaid
classDiagram
    class ScheduleManager {
        -List~Schedule~ _schedules
        -ConflictDetector _conflict_detector
        -ScheduleSearch _search_service
        -ScheduleStorage _storage
        +add_schedule(schedule, allow_conflicts)
        +add_recurring_series(recurring, allow_conflicts)
        +update_schedule(schedule_id, ...)
        +cancel_schedule(schedule_id)
        +delete_schedule(schedule_id)
        +get_schedules(sort_by_start)
        +render_table(sort_by_start)
    }

    class Schedule {
        -int _schedule_id
        -String _title
        -String _description
        -DateTime _start_date
        -DateTime _end_date
        -String _category
        -ScheduleStatus _status
        +create_schedule(...)
        +edit_schedule(...)
        +cancel_schedule()
        +to_dict()
        +from_dict(data)
    }

    class RecurringSchedule {
        -RecurrenceType _recurrence_type
        -int _recurrence_interval
        -Date _recurrence_end_date
        +set_recurrence(type, interval, end_date)
        +generate_recurrence()
    }

    class ScheduleStorage {
        -Path _file_path
        -String _file_format
        +save_data(schedules)
        +load_data()
    }

    class ConflictDetector {
        +detect_overlap(schedule1, schedule2)
        +check_conflict(schedule, existing)
        +has_conflict(schedule, existing)
    }

    class ScheduleSearch {
        +search_by_date(date, schedules)
        +filter_by_category(category, schedules)
        +filter_by_status(status, schedules)
        +search_by_keyword(keyword, schedules)
    }

    class RecurrenceType {
        <<enumeration>>
        DAILY
        WEEKLY
        MONTHLY
        +from_str(value)
    }

    class ScheduleStatus {
        <<enumeration>>
        SCHEDULED
        CANCELLED
        +from_str(value)
    }

    ScheduleManager "1" o-- "*" Schedule
    ScheduleManager *-- ConflictDetector
    ScheduleManager *-- ScheduleSearch
    ScheduleManager ..> ScheduleStorage
    RecurringSchedule --|> Schedule
    RecurringSchedule --> RecurrenceType
    Schedule --> ScheduleStatus
```

---

## Project Structure

```text
chronosync/
├── scheduling/
│   ├── __init__.py               # Public package exports
│   ├── schedule.py               # Core Schedule entity & serialization
│   ├── recurring_schedule.py     # RecurringSchedule subclass & expansion
│   ├── schedule_manager.py       # Central ScheduleManager coordinator
│   ├── conflict_detector.py      # Time-overlap conflict detection
│   ├── schedule_search.py        # Date, category, status, and keyword queries
│   ├── schedule_storage.py       # JSON and CSV persistence handler
│   ├── enums/
│   │   ├── __init__.py
│   │   ├── recurrence_type.py    # RecurrenceType enum (DAILY, WEEKLY, MONTHLY)
│   │   └── schedule_status.py    # ScheduleStatus enum (SCHEDULED, CANCELLED)
│   └── utils/
│       ├── __init__.py
│       ├── date_helpers.py       # Interval overlap, month clamping & ISO helpers
│       └── formatters.py         # Summary & ASCII table renderers
├── examples/
│   ├── __init__.py
│   └── demo_recurring_and_conflicts.py
├── tests/
│   ├── __init__.py
│   └── test_chronosync.py        # Unit & integration test suite
├── main.py                       # Primary end-to-end verification demo
├── pyproject.toml                # PEP 621 build & packaging configuration
├── setup.cfg                     # Setuptools & test runner metadata
└── README.md
```

---

## Running Demos & Unit Tests

```bash
# 1. Run primary end-to-end verification demo
python main.py

# 2. Run monthly recurrence clamping & conflict edge-case demo
python examples/demo_recurring_and_conflicts.py

# 3. Run the automated unit test suite
python -m unittest discover -s tests -v
```

---

## Sample Output

Output of `python main.py`:

```text
====================================================================
CHRONOSYNC — PHASE 3 VERIFICATION & CLASS INTERACTION DEMO
====================================================================

[1. ConflictDetector Blocked Overlap] Schedule 'Overlapping Sync Call' conflicts with existing schedule(s): OOP Phase 3 Integration Review

[2. RecurringSchedule Expanded] Added 3 weekly occurrences.

[3. Current Schedule Table]
ID  | Title                          | Category | Time Window              | Status
----+--------------------------------+----------+--------------------------+----------
1   | OOP Phase 3 Integration Review | Academic | 2026-12-07 09:00 - 10:30 | SCHEDULED
2   | Advanced Database Indexing Lab | Academic | 2026-12-07 13:00 - 14:30 | SCHEDULED
3   | Evening Gym Session            | Personal | 2026-12-08 17:00 - 18:00 | CANCELLED
501 | Group 4 Weekly Standup         | Academic | 2026-12-09 15:00 - 15:45 | SCHEDULED
502 | Group 4 Weekly Standup         | Academic | 2026-12-16 15:00 - 15:45 | SCHEDULED
503 | Group 4 Weekly Standup         | Academic | 2026-12-23 15:00 - 15:45 | SCHEDULED

[4. ScheduleSearch Results] Dec 7 events=2 | Active=5 | Academic=5
[5. ScheduleStorage Verified] JSON (6 records) & CSV (6 records) round-trip matched 100%.
```

---

## Group Information

- **Course:** Object-Oriented Programming
- **Section:** DS2A
- **Group:** Group 4 — Scheduling Module (**ChronoSync**)

| Role | Member |
| :--- | :--- |
| **Leader** | MADORABLE, Iera Shane |
| **Coder** | LOFRANCO, Seth Xaviery L. |
| **Tester** | OLE, Prince Argi R. |
| **Documenter** | SOLLANO, Beatrice Mae M. |
| **GitHub Manager** | CALIMPON, Elsie Angela Tumampos |