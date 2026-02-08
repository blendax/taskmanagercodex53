# Pulseboard Task Manager: Design Spec & Decisions

## 1. Scope
This repository contains a single-page task manager implemented in vanilla HTML/CSS/JS with two versions:
- `index.html` (V1): local-first storage in browser `localStorage`
- `index-v2.html` (V2): same app behavior plus optional synced-folder persistence

## 2. Product Goals
- Fast, offline-capable task management in a single-file deployment.
- Rich task operations without frameworks:
  - Projects
  - Filtering
  - Inline editing
  - Subtasks
  - Recurring tasks
  - Tags
  - Drag-and-drop organization
- Keyboard-first productivity (`Cmd/Ctrl+S`, `N`, `D`, `Delete`).
- Polished UI with light/dark theme persistence.

## 3. Functional Requirements Mapping
- Task list fields: title, description, due date, priority, completed status.
- Sidebar: projects + status/priority/due filters + collapse control.
- Persistence: debounced autosave after 2 seconds of inactivity.
- Shortcuts:
  - `Cmd/Ctrl+S`: force save
  - `Cmd/Ctrl+N`: new task
  - `Cmd/Ctrl+D`: mark selected task complete
  - `Cmd/Ctrl+Delete` (or Backspace): delete selected task
- Theming: persisted with a dedicated theme key.
- Drag/drop:
  - Reorder within project
  - Move across projects (drop on project in sidebar)
- Extended task features: subtasks, recurring rules (`none|daily|weekly|monthly`), tags, inline editing.

## 4. Architecture Decisions
### 4.1 Single-file SPA
Decision: keep each version in one HTML file with embedded CSS and JS.
Reason:
- Zero build pipeline and simple portability.
- Easy local execution and quick edits.
Tradeoff:
- Larger files and tighter coupling of UI/state logic.

### 4.2 State as a Plain JS Object
Decision: store app state in one normalized object containing `projects`, `tasks`, `filters`, `ui`, and `meta`.
Reason:
- Predictable render/update path.
- Straightforward serialization.
Tradeoff:
- Full re-render approach in many interactions can be less efficient than granular reactive updates.

### 4.3 IDs and Ordering
Decision:
- Use UUIDs (`crypto.randomUUID` fallback included).
- Keep task order as numeric increments (`10, 20, 30...`) and reindex after moves.
Reason:
- Stable IDs for editing/drag/drop.
- Simple ordering and reorder logic.
Tradeoff:
- Reindexing is O(n) per project move/reorder.

## 5. Persistence Strategy
### 5.1 V1 (`index.html`)
- Primary storage: `localStorage` key `pulseboard_state_v1`.
- Autosave: debounced 2 seconds.
- Force save: `Cmd/Ctrl+S`.
- Theme key: `pulseboard_theme_v1`.

### 5.2 V2 (`index-v2.html`)
- Local cache key: `pulseboard_state_v2_cache`.
- Theme key: `pulseboard_theme_v2`.
- Storage settings key: `pulseboard_storage_settings_v2`.
- Two backends:
  - `local`: browser-only
  - `folder`: JSON file (`pulseboard-data-v2.json`) in user-selected folder
- Folder backend uses File System Access API and stores folder/file handles in IndexedDB for reconnect behavior.
- If folder mode is selected but unavailable/offline, local cache still saves to prevent data loss.

Decision:
- Always write local cache even when folder backend is active.
Reason:
- Recovery and resilience against permission/session interruptions.

## 6. UI/UX Decisions
- Visual hierarchy uses a collapsible left rail + main task workspace.
- Filter controls duplicated in sidebar and top toolbar for discoverability.
- Save/storage badges give immediate persistence status.
- Inline editing avoids modal-heavy workflows.
- Responsive behavior:
  - Desktop: split-pane app shell
  - Mobile: stacked layout and wrapped controls

## 7. Recurring Task Behavior
Decision:
- Completing a recurring task creates a new task instance with next due date and reset subtask completion state.
Reason:
- Preserves completion history while keeping forward schedule continuity.
Tradeoff:
- Can create many historical rows over time; archival strategy is future work.

## 8. Security & Data Hygiene
- Sensitive local files are ignored by default via `.gitignore`:
  - `/data/`
  - `.DS_Store`
- Repository history was rewritten to remove previously committed `data/` content.
- Note: if any real secrets were exposed previously, credential rotation is still required.

## 9. Known Limitations
- Folder sync depends on browser support for File System Access API (best in Chromium-based browsers).
- No server-side multi-user conflict resolution; in cross-device use, latest write effectively wins.
- No automated test suite yet; verification is manual/runtime-based.

## 10. Future Enhancements
- Explicit conflict-resolution UI for folder mode (newer local vs newer folder snapshot).
- Import/export backups with versioned migration helpers.
- Optional archival/completed-task cleanup policy.
- Add lightweight test coverage for core state operations.
