# Dual-Calendar Student & Leader Organizer

A single-file static web application that separates academic commitments (**School**) from student government and organization deliverables (**Student Leader**) inside one unified monthly calendar.

- **Live Demo:** https://rexydvalencia-oss.github.io/student-leader-calendar/ (coming in v1.0)
- **Stack:** HTML5, CSS3, Vanilla JavaScript, `localStorage`
- **Architecture:** Zero dependencies, desktop-first, single-file deployment

## Features
- **Three-Way Filter:** Toggle between **All**, **School**, and **Student Leader** views to keep coursework and org work visually isolated—or merge them to spot schedule conflicts.
- **Local Persistence & Backup:** Saves automatically to browser `localStorage`, with manual **Export JSON** and **Import JSON** buttons for moving data across devices.
- **Everyday Utilities (Planned for v1.1):**
  - Automatic Conflict Detector (flags dates with both School and Leader events)
  - Today Strip & Top 3 Deadline Countdowns
  - Sub-task checklists inside individual events
  - Weekly recurring event support
  - One-click `.ics` export for Google Calendar
  - Minimalist single-color print view

## Data Schema
Events are stored as a JSON array in `localStorage` under `dual_calendar_events_v1`:

```json
{
  "id": "evt_1735689600000",
  "title": "Midterm Examination",
  "date": "2027-01-25",
  "category": "school",
  "priority": "high",
  "notes": "Bring permit and pen",
  "completed": false,
  "checklist": [],
  "recurrence": "none"
}
