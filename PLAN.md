# Plan: Personal To-Do App

## Goal
A minimal to-do tracker for personal use, delivered as a single HTML page. It tracks only two things per item: the **task** and its **status**.

## Technology choice
**One `index.html` file** with plain HTML, CSS and JavaScript. Data is saved in the browser's **`localStorage`**.

Why:
- No build step, install or server. Double-click the file to use it.
- No dependencies to maintain.
- Private and works offline.
- Easy to modify later.

### Alternatives considered
| Option | Why not |
|---|---|
| React/Vue + build tooling | Too heavy for a personal list. |
| Node/Python backend + database | Needs a running server. Only worth it for multi-device sync. |
| Cloud backend (Firebase, Supabase) | Adds accounts and setup. |

## Scope (decided)
Each item has:
- **Task**: free text
- **Status**: one of `To do`, `In progress`, `Done`
- **Priority**: one of `Low`, `Medium`, `High` (default `Medium`)

Features:
- Add a task (Enter key or Add button), choosing its priority. New tasks start as `To do`.
- Change status and priority via dropdowns on each row
- Two sections: **Active** (To do + In progress, sorted High to Low priority) and **Completed** (Done tasks stay in the list, moved down here)
- Edit task text (double-click)
- Delete a task
- Filter by status (All / To do / In progress / Done)
- Automatic persistence
- Light/dark mode following the system setting; responsive layout

Added later at the user's request: done timestamps (`doneAt`), file attachments (contents in IndexedDB, metadata in the task), drag-and-drop attach, Auto/Light/Dark theme with a light-mode brightness slider, optional due dates (`due`, "YYYY-MM-DD"; overdue/today highlight; within a priority, earlier due date sorts first).

Out of scope: tags, reordering, export/import, sync.

## Implementation steps
1. **Data model:** `{id, text, status, priority}` (older saved tasks without a priority load as Medium); stored as a JSON array under one localStorage key.
2. **Page structure:** header, input row, filter bar, task list.
3. **Styling:** CSS variables, dark-mode media query, mobile-friendly layout.
4. **Logic:** add, change status, edit, delete, filter, render; save/load wrapped in try/catch.
5. **Polish:** keyboard support (Enter to add/save, Esc to cancel edit), empty-state message, accessible labels.
6. **Test:** open in a browser, exercise every feature, reload to confirm persistence.

## File layout
```
ToDo/
  PLAN.md      this document
  index.html   the whole app
```

## Known limitations
- localStorage is per browser and per device: no sync between devices.
- Clearing browser data erases the list.
- OneDrive backs up the HTML file, not the data stored in the browser.

## Status
Built. `index.html` is complete.


## Build plan: five "world class" features (orchestrated)

All five edit the same single file, so they are built strictly one after another, never in parallel. Each stage is done by one sub-agent that implements, tests in a real browser over a temporary localhost server, and reports. Before each stage `index.html` is copied to the scratchpad (`backup-stageN.html`) so a bad stage can be rolled back. A stage is accepted only after the orchestrator re-checks its report and runs a regression pass.

| Stage | Feature | Depends on | Key design points |
|---|---|---|---|
| 1 | Export / import backup (BUILT) | none (do first: it locks the data shape) | One JSON file: tasks + theme prefs + attachments (blobs as base64). Import validates, then replaces or merges; never silently overwrites without a confirm. Must include `due`, `doneAt`, `attachments`. |
| 2 | Search + undo delete (BUILT) | 1 | Search box filters text and attachment names (case-insensitive). Delete shows an "Undo" toast for ~6 s; IndexedDB files are only deleted when the toast expires (or is replaced). |
| 3 | Recurring tasks (BUILT) | 2 | Optional `repeat` = daily/weekly/monthly on a task (needs a due date). Marking Done keeps the finished task and creates the next one with the advanced due date (month-end safe). |
| 4 | Today view + reminders (BUILT) | 3 | "Due today / overdue" filter button with count; tab title shows the count; optional Notification when a task becomes due (permission only requested on a click). |
| 5 | Keyboard + installable (BUILT) | 4 | Shortcuts: `n` add, `/` search, arrows + Space on rows, `?` help. Optional `manifest.json` + `sw.js` for install/offline; `index.html` must still work alone from file://. |

Rules for every stage: ES5 style in one IIFE; no dependencies; keep `load()` backward compatible; add nothing out of the stage's scope; update this file and the Architecture section of CLAUDE.md; clean up any test data and stop only the server process it started.

### Stage 1 notes (built)
Header Backup / Restore buttons. Backup file: `{app:'todo-tracker', version:1, exportedAt, tasks, theme, files:[{fid,name,type,data(base64)}]}`, built as Blob parts (no giant string join), blobs read via FileReader. Restore validates strictly (rejects with a message, changes nothing), then confirm(): OK = replace, Cancel = merge (add ids not present; theme untouched on merge). Attachment files are written to IndexedDB before tasks change; legacy `data` attachments pass through unchanged. Tested in a real browser over localhost: roundtrip with 2 MB attachment, merge, 7 invalid-file cases, empty backup.

### Stage 5 notes (built)
Shortcuts (document keydown, ignored in input/textarea/select/contenteditable or with ctrl/alt/meta): `n` add box, `/` search, Down/Up move a highlighted row (`focusedId`, tracked by task id, re-applied at the end of `render()` via `applyRowFocus()`, shown with `aria-current="true"` on the `li`, rows carry `data-id`), Space toggles done/todo via `setStatus` (ignored when a button has focus so toast Undo still works), `e` edits, Delete/Backspace deletes via `removeTask` (Undo toast), `?` help overlay, Escape closes overlay / clears row focus. Optional extra files `manifest.json`, `icon.svg`, `sw.js` (network-first for index.html with cache fallback, cache-first for manifest/icon, versioned cache, old caches deleted, skipWaiting + clients.claim). `index.html` injects the manifest link and registers `sw.js` only when the protocol is http(s) and `serviceWorker` exists, inside try/catch; from file:// it behaves as before. The "one file" rule still holds for `index.html` itself: the extras are optional and the app works without them.

### Stage 4 notes (built)
"Due (N)" filter = not done and `due <= todayStr()` (`isDue`, `dueCount`); combines with search. Tab title is "(N) To-Do Tracker" (set in `render()`). A 60 s timer and `visibilitychange` call `tick()`, which re-renders when the local date differs from `lastDay` (midnight rollover), re-syncs the button and runs `checkNotify()`. Header "Reminders" toggle: permission is requested only from its click. Preference plus the per-day notified set `{enabled, day, ids}` live under the new key `todo-tracker-notify`; at most one summary Notification per local day per task id, none for done tasks, set saved before the notification is shown so a reload cannot repeat it. Toggle is disabled with an explanatory title when Notification is missing or denied; all notification code is try/catch-guarded. Tested in a real browser over localhost with a stubbed Notification.

### Stage 3 notes (built)
`repeat` ("daily"|"weekly"|"monthly") only exists on a task that has a `due`; clearing the due deletes it, and the per-row/add-form repeat selects are disabled without a due. In `setStatus`, completing a repeating task creates a successor (same text/priority/repeat, status todo, advanced due, no doneAt, no attachments) and deletes `repeat` from the finished task, so done -> todo -> done on that instance can never spawn a second copy. Due advances from the existing due date (not today), repeating until >= today; date math is on y/m/d numbers (`addDays`, `addMonth` with month-end clamping, `nextDue`). Row shows a "↻ daily" badge. `load()` and `validateBackup()` drop invalid repeat values (and repeat without due); export includes `repeat` as part of the task. Tested in a real browser over localhost.

### Stage 2 notes (built)
Search box in the toolbar beside the filters (not rebuilt by `render()`; UI-only state), matching task text and attachment names, combined with the status filter. Undo delete: 6 s toast; files deleted only on expiry, replacement by a newer delete, pagehide, or restore; `sweepOrphans()` at startup removes unreferenced files (a delete inside pagehide did not reliably finish). Tested in a real browser over localhost.

