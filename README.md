# WordRush

A zero-build, zero-dependency static site — two self-contained HTML pages plus a Kanban launch board.

| Page | Path | What it is |
|------|------|------------|
| **Landing** | `/` ([index.html](index.html)) | Marketing front door — "dusk arcade" hero, ambient falling-letter canvas, keycap CTAs. |
| **Game** | `/game.html` | The WordRush typing arcade game — flat "sunset arcade" look, synthesized sound, reactive mascot. All vanilla JS. |
| **Launch Board** | `/launch-board.html` | A dark, drag-and-drop Kanban board (To do / In progress / Done) with a mission-readiness loading screen, create/edit/delete tickets, and assignees. Seeded from a sample GTM launch plan. |

## Running locally

No build step, no package manager. Open the files directly in a browser, or serve the folder:

```bash
python3 -m http.server 4173
```

Then visit `http://localhost:4173/` (landing) or `/game.html` / `/launch-board.html`.

## Deploying

Static site — deploys as-is on Vercel (framework preset: **Other**, no build command, output = repo root).
