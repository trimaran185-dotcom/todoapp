# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A personal to-do tracker delivered as a single self-contained file, `index.html` (HTML + CSS + vanilla JS in one file). `PLAN.md` records the design decisions and scope (including what is explicitly out of scope: due dates, tags, reordering, export/import, sync). Check it before adding features.

There is no build step, package manager, linter, or test suite, and the folder is not a git repo. To run it, open `index.html` in a browser. Verify changes by exercising the features manually and reloading to confirm persistence.

Optional extras for install/offline over http(s): `manifest.json`, `icon.svg`, `sw.js`. `index.html` never depends on them and still works alone from file://.

## Constraints

- Keep it one file with no dependencies, no build tooling, and no server. This is a deliberate choice in `PLAN.md`.
- The JS is ES5-style (`var`, `function`, an IIFE). Match that style rather than introducing `let`/arrow functions/modules.

## Architecture

All logic lives in one IIFE at the bottom of `index.html`:

- **State**: a module-level `tasks` array of `{id, text, status, priority}`, plus `filter` and `editingId`. `status` is `todo | progress | done`. `priority` is `high | medium | low`.
- **Persistence**: the whole array is JSON-serialized to `localStorage` under the key `todo-tracker-v1`. Every mutator (`addTask`, `setStatus`, `setPriority`, `setText`, `removeTask`) calls `save()` and then `render()`. `load()` defaults a missing `priority` to `medium`, so older saved data stays compatible. If you change the data shape, keep `load()` backward compatible or bump the key.
- **Rendering**: `render()` rebuilds the DOM from scratch on every change (no framework, no diffing). It filters by status, then splits tasks into **Active** (todo + in progress) and **Completed** (done). Each group is sorted by priority rank (high first), with ties keeping insertion order. `renderItem()` builds each `<li>`, including the inline edit input when `editingId` matches.
- **Edit flow**: double-click sets `editingId` and re-renders. Enter or blur commits, and Escape cancels. The `finished` flag stops the commit from running twice (Enter followed by blur).
- **Backup/restore**: header Backup/Restore buttons. `exportBackup()` reads every attachment blob from IndexedDB (`blobToBase64` via FileReader) and downloads `todo-backup-YYYY-MM-DD.json` (`{app:"todo-tracker", version:1, exportedAt, tasks, theme, files:[{fid,name,type,data}]}`), assembled as Blob parts. `validateBackup(text)` strictly checks and sanitizes (unknown fields dropped, legacy `data` attachments kept); `applyRestore(res, replace)` writes files to IndexedDB first (`base64ToBlob`), then replaces or merges tasks (confirm: OK = replace, Cancel = merge by id; theme restored only on replace). Bump `BACKUP_VERSION` if the format changes.
- **Search**: the `#search` input (with a `×` clear button) sits in the toolbar next to the filters, outside `render()` so focus/caret survive re-renders. `query` is UI-only state (not persisted). `render()` keeps tasks matching both the status filter and `query` (case-insensitive substring of task text or attachment names); empty-state text differs for "no matches".
- **Undo delete**: `removeTask(id)` splices the task out (saving immediately) and stores `pending = {task, index, timer}`; the `#toast` live region (`role="status"`) shows "Task deleted — Undo" for `UNDO_MS` (6 s). `undoDelete()` re-inserts at the original index and saves. `finalizePending()` deletes the task's IndexedDB files; it runs on timer expiry, when a newer delete replaces the pending one, on `pagehide`, and before a restore applies. `sweepOrphans()` runs at startup and removes IndexedDB files no task references (covers pagehide deletes that didn't finish). Single-attachment removal is not undoable.
- **Recurring tasks**: optional `repeat` (`daily|weekly|monthly`) on tasks with a `due`. `setStatus` to done spawns a successor via `nextDue()` (local y/m/d arithmetic: `addDays`, `addMonth` with clamping; advances from the old due until >= today) and deletes `repeat` from the finished task, which prevents duplicate spawns on done/todo toggling. `setDue` clears `repeat` when the due is cleared; `setRepeat` ignores it without a due. `load()` and `validateBackup()` drop invalid `repeat`.
- **Due filter and reminders**: the `due` filter (`isDue`: not done, `due <= todayStr()`) shows "Due (N)"; `render()` sets `document.title` to `(N) To-Do Tracker`. `tick()` (60 s interval + `visibilitychange`) re-renders on local date change and runs `checkNotify()`. Reminder preference and the per-day notified-id set are stored under a separate localStorage key, `todo-tracker-notify` (`{enabled, day, ids}`); permission is requested only from the Reminders button click, and everything degrades silently when `Notification` is missing or denied.
- **Keyboard shortcuts**: one document `keydown` handler (n, /, arrows, Space, e, Delete, ?, Escape), inactive while typing in form fields. The highlighted row is tracked by `focusedId` and re-applied by `applyRowFocus()` at the end of `render()` (`aria-current="true"` on the `li`, which has `data-id`). Space and Delete go through `setStatus` / `removeTask`.
- **Install/offline**: at the end of the IIFE, only on http(s) with `serviceWorker` support, the manifest link is injected and `sw.js` registered (try/catch). `sw.js` is network-first for index.html, cache-first for manifest/icon; bump `CACHE` when changing the precache list.
- **Styling**: CSS variables in `:root` with a `prefers-color-scheme: dark` override. Status and priority colors are driven by `data-status` and `data-prio` attributes on the `<select>` elements. `setText` is the only mutator that does not re-render, because the edit handler re-renders itself.
