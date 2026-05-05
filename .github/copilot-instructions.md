# Copilot Instructions for Pulseboard Task Manager

## Build, test, and lint commands
This repo has no build system, package manager manifest, test runner, or linter configuration.

- Full build: none
- Full test suite: none
- Lint: none
- Run a single test: none (no automated tests are configured)

For manual verification, open either `index.html` (V1) or `index-v2.html` (V2) in a browser and validate behavior in-app.

## High-level architecture
The app is delivered as two standalone single-file SPAs with embedded CSS/JS:

- `index.html` (V1): local-first persistence using `localStorage`
- `index-v2.html` (V2): same UI/task model plus optional folder sync through the File System Access API, with IndexedDB for persisting handles

Both versions share the same core flow:

1. Bootstrap state with `normalizeState(load...() || createDefaultState())`
2. Render with `renderAll()` (`renderProjects()` + `renderTasks()`)
3. Mutations update in-memory `state`
4. Persist via debounced save (`SAVE_DEBOUNCE_MS = 2000`)

State shape is consistent across versions:

- `projects[]`
- `tasks[]`
- `filters` (`status`, `priority`, `due`)
- `ui` (`selectedProjectId`, `selectedTaskId`, `sidebarCollapsed`)
- `meta` (`lastSavedAt`)

V2 persistence layering:

- Always writes local cache (`LOCAL_CACHE_KEY`) first
- If `storageSettings.backend === "folder"` and folder is ready, also writes `pulseboard-data-v2.json`
- If folder backend is selected but unavailable, it preserves local saves and updates UI badges/toasts accordingly

## Key conventions in this codebase
- Keep V1 and V2 behavior aligned for task/project UX; V2 should only diverge for storage-related behavior.
- Preserve storage keys and version naming:
  - V1: `pulseboard_state_v1`, `pulseboard_theme_v1`
  - V2: `pulseboard_state_v2_cache`, `pulseboard_theme_v2`, `pulseboard_storage_settings_v2`
- Normalize external/persisted data through `normalizeState(...)` before use; do not assume loaded payloads are valid.
- Use UUID-style IDs via `uid()` (crypto UUID when available, fallback otherwise).
- Maintain task ordering with `order` increments of 10 and project-level reindexing after moves/reorders.
- Escaping is explicit via `esc(...)` before interpolating user-controlled text into HTML strings.
- Recurring task completion semantics: marking a recurring task complete spawns the next instance and resets subtask completion on the spawned task.
- Keyboard shortcuts are command/control based and implemented globally (`Cmd/Ctrl+S`, `Cmd/Ctrl+N`, `Cmd/Ctrl+D`, `Cmd/Ctrl+Delete|Backspace`); keep `isEditable(...)` guard behavior intact.
- Save status and storage status are part of UX contract (`saveBadge`, `storageBadge`, toast messages); update them when changing persistence flow.
