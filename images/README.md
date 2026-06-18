# 🖼️ Images

This folder holds the visual assets referenced across the challenge. The Markdown files link to the filenames below.

**The core assets are now included** as PNGs, alongside their editable **SVG source files**:

- `banner.png` — the README banner.
- `judging-rubric.png` — the weighted rubric diagram (Day 4, Day 30).
- `pitch-structure.png` — the 3-minute pitch flow (Day 23).
- `mvp-scope.png` — the MoSCoW scoping diagram (Day 12).

The matching `*.svg` files are the sources. Edit an SVG, then regenerate the PNG (on macOS the PNGs were produced with `qlmanage`/Pillow; any SVG-to-PNG tool works — e.g. `rsvg-convert banner.svg -o banner.png`). The optional week-divider graphics below are **not yet created** — they're documented so a contributor can add them without breaking links; until then their `![alt text](path)` references simply show alt text, which is intentional and accessible.

## Referenced assets

| Filename | Referenced in | Suggested content | Recommended size |
| --- | --- | --- | --- |
| `banner.png` | `README.md` (top) | The project banner: a trophy or rocket beside the words **"30 Days of Hackathon"**. Sets the tone — bold, friendly, motivating. | ~1280×320 px |
| `week-1-foundations.png` | (optional) Day 1 intro | A simple divider graphic for Week 1 — "Foundations." | ~1200×200 px |
| `week-2-team-idea.png` | (optional) Day 8 intro | Divider for Week 2 — "Team & Idea." | ~1200×200 px |
| `week-3-build-fast.png` | (optional) Day 15 intro | Divider for Week 3 — "Build Fast." | ~1200×200 px |
| `week-4-win-the-room.png` | (optional) Day 22 intro | Divider for Week 4 — "Win the Room." | ~1200×200 px |
| `judging-rubric.png` | Day 4, Day 30 | A diagram of a sample judging rubric (Impact, Technical, Design, Presentation) with example weightings. | ~1000×700 px |
| `pitch-structure.png` | Day 23 | A diagram of the 3-minute pitch flow: Hook → Problem → Solution → Demo → Ask. | ~1000×500 px |
| `mvp-scope.png` | Day 12 | A "scope triangle" / must-have vs nice-to-have visual for MVP planning. | ~1000×600 px |

## Guidelines for adding images

- **Always keep the filename** the Markdown expects, or update every reference if you rename.
- **Add meaningful alt text** wherever an image is embedded (already done in the lessons).
- **Prefer `.png` or `.svg`** for diagrams and `.jpg` for photos.
- **Keep file sizes reasonable** (compress large PNGs) so the repo stays light to clone.
- **Use your own art or properly licensed assets only.** Credit sources where required.

## Want to contribute artwork?

Diagrams and a polished banner make the challenge far more inviting. If you'd like to design any of the assets above, see [CONTRIBUTING.md](../CONTRIBUTING.md) and open a pull request. 🎨
