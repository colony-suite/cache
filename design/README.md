# Cache designs

Design source files for Cache, exported from the design canvases.

| Folder | What it holds | Live canvas |
| --- | --- | --- |
| `focus-dashboard/` | Focus dashboard, Bento board layout (`Main.dc.html`), with a task widgets board in customization mode (`MainTasks.dc.html`) and the arranging state with the panel minimized (`MainEdit.dc.html`). Also the sidebar states (`Sidebar.dc.html`), the settings dialog (`Settings.dc.html`, `SettingsFocus.dc.html`), and one page per v1 tool: `Tasks`, `Projects`, `Calendar`, `Notes`, `Cards`, `Habits`, `Goals`, `Review` and `CheckIn`. `canvas.json` lists the canvas pages (Dashboard, Sidebar, Tools) and their boards. | [Cache focus dashboard](https://claude.ai/artifact/Ky5gCGJ5RCZ7JDwRqpqQf7) |

The `.dc.html` files are design canvas boards. Each one is interactive: widgets, the focus timer, customization mode and the settings dialog all work in the canvas.

## Focus dashboard at a glance

- **Layout:** a bento grid of widgets that always packs into full rows of four. Widgets are added by dragging them from the Customize panel onto the board, and they can be moved and resized only in customization mode. Content grows to fill a widget, and a widget can't be made taller than its content.
- **v1 widgets:** tasks (list, board or Eisenhower, several allowed, each with its own settings), up next, scratchpad, flashcards, habits, week budget, focus stats, goals, energy check-in and daily review. Git widgets (review queue, CI, branch, issues) are shown as "Coming later".
- **Focus timer:** floats over every page, can be dragged and locked in place, and links to a task or window. Presets: Deep work 90 (default), Quick wins 25, Learn 45, Plan the week 25 and Wind down 15.
- **Sidebar:** a slim fixed icon rail that expands with labels on hover. Dark mode toggle and the user avatar are at the bottom, and the avatar opens the settings dialog.
- **Style:** Cache brand (forest `#2F4A3A`, sage `#7A9E7E`, light sage `#B7CDB9`, background `#EEF2EC`, dark background `#111A15`), Fraunces headings, Inter body, JetBrains Mono for the timer, small corner radii (6px cards and controls, 4px inner tiles).
