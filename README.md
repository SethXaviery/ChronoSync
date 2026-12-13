# ChronoSync
ChronoSync is a Python-based scheduling module built with object-oriented programming. It lets users create, edit, and cancel schedules, set daily, weekly, or monthly recurring events, and get warned when events overlap. Users can also search schedules by date, filter them by category or status, and save or load their data from a file.

## Features

•schedule search

•schedule conflict

•schedule manager

•schedule

•schedule storage

•schedule recurring 

### 1. Search (`schedule_search.py`)

Finds events in a schedule.

| Method | Description |
|--------|-------------|
| `search_by_date(date)` | Returns all events on a given date |
| `filter_by_category(category)` | Returns events in a given category |
| `filter_by_status(status)` | Returns events with a given status |

### 2. Conflict (`conflict_detector.py`)

Warns when two events overlap.

| Method | Description |
|--------|-------------|
| `has_conflict(event)` | Checks if an event overlaps with an existing event |
| `get_conflicts(event)` | Returns the list of events that overlap with the given event |

### 3. Manager (`schedule_manager.py`)

Handles the main actions on events.

| Method | Description |
|--------|-------------|
| `create_event(...)` | Creates a new event and warns if it conflicts with another |
| `edit_event(event_id, **changes)` | Edits an existing event |
| `cancel_event(event_id)` | Cancels an event |

### 4. Schedule (`schedule.py`)

Stores the details of an event and keeps the list of events.

| Class | Description |
|-------|-------------|
| `Event` | Stores the details of an event (title, date, time, category, status) |
| `Schedule` | Keeps the list of events |

### 5. Storage (`schedule_storage.py`)

Saves and loads the schedule data from a file.

| Method | Description |
|--------|-------------|
| `save(schedule, filename)` | Saves the schedule to a file |
| `load(filename)` | Loads a schedule from a file |

### 6. Recurring (`recurring_schedule.py`)

Handles events that repeat (daily, weekly, or monthly).

| Class / Method | Description |
|----------------|-------------|
| `RecurringEvent` | Inherits from `Event` and adds the repeat details |
| `get_occurrences(start, end)` | Returns the dates the event repeats on |

## OOP Concepts Implemented

| Concept | Where it is used |
|---------|------------------|
| Classes and Objects | Each part of the module is a class: `Event`, `Schedule`, `ScheduleManager`, `ConflictDetector`, `ScheduleSearch`, and `ScheduleStorage`. Objects are created in `main.py`, for example `schedule = Schedule()` and `meeting = Event(...)`. |
| Abstraction | `ScheduleManager` gives simple methods like `create_event()`, `edit_event()`, and `cancel_event()`. The user does not need to know how conflict checking or saving works inside. |
| Inheritance | `RecurringEvent` inherits from `Event`, so it reuses the event details (title, date, time, category, status) and only adds the repeat details. |
| Encapsulation | The event details and the list of events are stored as private attributes (like `_events`) inside the `Event` and `Schedule` classes. They are changed only through methods. |
| Polymorphism | `RecurringEvent` overrides a method of `Event` (for example `__str__`), so the same method call works for both normal and recurring events. |
| Enums | `RecurrenceType` and `ScheduleStatus` hold the fixed set of allowed values for how often an event repeats and the status of an event. |

## UML Class Diagram

```mermaid
classDiagram
    class ScheduleManager {
        -List~Schedule~ schedules
        +add_schedule(schedule)
        +update_schedule(schedule_id)
        +delete_schedule(schedule_id)
        +get_schedules()
    }

    class Schedule {
        -int schedule_id
        -String title
        -String description
        -DateTime start_date
        -DateTime end_date
        -String category
        -ScheduleStatus status
        +create_schedule()
        +edit_schedule()
        +cancel_schedule()
    }

    class RecurringSchedule {
        -RecurrenceType recurrence_type
        -int recurrence_interval
        -Date recurrence_end_date
        +set_recurrence()
        +generate_recurrence()
    }

    class ScheduleStorage {
        -String file_path
        -String file_format
        +save_data(schedules)
        +load_data()
    }

    class ConflictDetector {
        +check_conflict(schedule)
        +detect_overlap(schedule1, schedule2)
    }

    class ScheduleSearch {
        +search_by_date(date)
        +filter_by_category(category)
        +filter_by_status(status)
    }

    class RecurrenceType {
        <<enumeration>>
        DAILY
        WEEKLY
        MONTHLY
    }

    class ScheduleStatus {
        <<enumeration>>
        SCHEDULED
        CANCELLED
    }

    ScheduleManager "1" o-- "*" Schedule
    ScheduleManager ..> ScheduleStorage
    ScheduleManager ..> ConflictDetector
    ScheduleManager ..> ScheduleSearch
    RecurringSchedule --|> Schedule
    RecurringSchedule --> RecurrenceType
    Schedule --> ScheduleStatus
```
  

## Project Structure

```text
chronosync/
├── scheduling/
│   ├── __init__.py
│   ├── schedule.py
│   ├── recurring_schedule.py
│   ├── schedule_manager.py
│   ├── conflict_detector.py
│   ├── schedule_search.py
│   ├── schedule_storage.py
│   ├── enums/
│   │   ├── __init__.py
│   │   ├── recurrence_type.py
│   │   └── schedule_status.py
│   └── utils/
│       ├── __init__.py
│       ├── date_helpers.py
│       └── formatters.py
├── examples/
│   ├── __init__.py
│   └── demo_recurring_and_conflicts.py
├── tests/
│   ├── __init__.py
│   └── test_chronosync.py
├── main.py
└── README.md
```

## How to run

1. Install Python 3

### Steps

1. Clone the repository

   ```bash
   git clone <(https://github.com/SethXaviery/ChronoSync)>
   ```

2. Go to the project folder

   ```bash
   cd chronosync
   ```

## How to Use

### Run the demo program

From inside the `chronosync` folder, run:

```bash
python main.py
```

This runs every feature and prints the results to the terminal.

### Run the unit tests

```bash
python -m unittest discover
```

### Use the module in your own code

Create a Python file inside the `chronosync` folder, then import the classes you need:

```python
from datetime import datetime
from scheduling.schedule import Event, Schedule

schedule = Schedule()

meeting = Event("Group Meeting", datetime(2026, 12, 10, 9, 0), datetime(2026, 12, 10, 10, 0))
schedule.add_event(meeting)

print(schedule.search_by_date(datetime(2026, 12, 10)))

schedule.save("schedule.json")
```
## Sample Output

Output of `python main.py`:

```
===== CHRONOSYNC TEST =====

1. SEARCH
Events on 2026-12-10: 2
Events in category "School": 2

2. CONFLICT
WARNING: "DS2A Class" overlaps with "Group Meeting"

3. MANAGER
Event added: Group Meeting
Event edited: Group Meeting
Event cancelled: Group Meeting

4. SCHEDULE
Total events: 2

5. STORAGE
Schedule saved to schedule.json
Schedule loaded from schedule.json

6. RECURRING
Weekly event: 4 occurrences
```

## Group Information

**Course:** Object-Oriented Programming

**Section:** DS2A

**Group:** 4 Scheduling Module (Chronosync)

### Members

- CALIMPON, Elsie Angela Tumampos
- LOFRANCO, Seth Xaviery L.
- MADORABLE, Iera Shane
- OLE, Prince Argi R.
- SOLLANO, Beatrice Mae M.
