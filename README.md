# ChronoSync
ChronoSync is a Python-based scheduling module built with object-oriented programming. It lets users create, edit, and cancel schedules, set daily, weekly, or monthly recurring events, and get warned when events overlap. Users can also search schedules by date, filter them by category or status, and save or load their data from a file.

## Features

- Create, edit, and cancel events
- Conflict detection (warns when two events overlap)
- Recurring events (daily, weekly, monthly)
- Search by date
- Filter by category or status
- Save and load data from a file

## Classes

- `Event` - stores the details of an event
- `RecurringEvent` - inherits from `Event` and adds the repeat details
- `Schedule` - keeps the list of events and has the main methods
