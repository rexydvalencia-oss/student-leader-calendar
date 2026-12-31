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


## Testing & Edge-Case Audit

* **Conflict Detection Under Active Filters:** Verified that dates containing both a `School` and a `Student Leader` event retain the red conflict badge and agenda warning banner even when filtered to a single category.
* **Malformed JSON Import Guard:** Tested importing a corrupt `bad.json` file; confirmed the parser catches the error, alerts the user, and preserves existing `localStorage` events without overwriting state.
* **Weekly Recurrence & Countdowns:** Verified that weekly recurring events project across month boundaries and update correctly in the Top 3 Upcoming Countdowns strip when marked complete.
* **Sub-task Checklist Persistence:** Confirmed that nested checklist items and completion checkboxes survive full browser reloads via `localStorage`.
* **Print View Cleanup:** Verified via `@media print` that interactive controls, backup buttons, and the event creation form are hidden in print previews.
