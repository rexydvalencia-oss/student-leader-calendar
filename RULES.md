# Project Rules & Architectural Constraints

## 1. Core Stack
- **Single-file architecture:** Everything (HTML, CSS, vanilla JavaScript) must live inside `index.html`.
- **Zero external dependencies:** Do not use React, Tailwind, Bootstrap, jQuery, or CDN-hosted libraries.
- **Persistence:** Store all data client-side using `localStorage` under the key `dual_calendar_events_v1`.

## 2. Layout & Visual Identity
- **Desktop-first design:** Optimize for laptop/desktop viewing with clean spacing and readable typography.
- **Strict Dual-Calendar Color Separation:**
  - `school` (Academic: classes, quizzes, exams, deadlines): Blue (`#2563eb`)
  - `leader` (Student Leader: council meetings, org deliverables, events): Amber (`#d97706`)
- **Print View:** Include `@media print` rules that strip colors, buttons, and modals to output a single-color agenda sheet.

## 3. Data Model
Every event stored in the `events` array must follow this exact schema:
- `id`: String (`evt_<timestamp>`)
- `title`: String (required, non-empty)
- `date`: String (`YYYY-MM-DD`, required)
- `category`: String (`"school"` | `"leader"`)
- `priority`: String (`"normal"` | `"high"`)
- `notes`: String (optional)
- `completed`: Boolean
- `checklist`: Array of objects (`{ id, text, done }`)
- `recurrence`: String (`"none"` | `"weekly"`)

## 4. Security & Reliability Rules
- Never inject raw user input (titles, notes, checklist items) via `innerHTML` without escaping HTML characters; prefer `textContent` and `createElement`.
- Always handle empty states cleanly (zero saved events must show a helpful message, never `undefined` or blank UI).
- Never delete or overwrite existing functions when adding a new feature. Modify only what is requested.
