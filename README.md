# Cello

Cello is an experimental Rust engine for hand-drawn 2D animation coloring. Its goal is to let artists correct a line, fill a region, and revisit earlier choices without duplicating the entire canvas at every step.

## Design

- **Sparse canvas** — Allocate pixels in 64 × 64 tiles. Snapshots share unchanged tiles.
- **Editable history** — Keep alternate versions reachable after returning to an earlier edit.
- **Local processing** — Exercise the engine with synthetic frames in memory.

## Project status

Early engine development. There is no desktop application or downloadable release yet. In-memory history ends when the process exits. Crash recovery, durable storage, color-managed display, and editable PaintMan TGA interchange remain open research questions.

## Next milestones

1. Group changes across tile boundaries into a single undoable action.
2. Measure memory use and editing latency under a bounded history budget.
3. Test line repair and region fills against synthetic reference images.
