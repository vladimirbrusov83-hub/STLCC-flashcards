# STLCC Flashcard Generator — CLAUDE.md

## Project overview

Single-file HTML prototype for St. Louis Community College Library. Lets students generate flashcards from pasted or uploaded notes. No backend, no API key, no build step — everything runs in the browser.

**File:** `flashcard-generator.html` (the entire app lives here)
**Owner:** Yulia Brusova, STLCC Library

---

## Stack

- Vanilla HTML/CSS/JavaScript — no frameworks, no dependencies
- Source Sans Pro via Google Fonts (STLCC brand typeface)
- No build process — edit the file directly

---

## Key sections inside flashcard-generator.html

| Section | What it does |
|---|---|
| `:root` CSS vars | Brand colors — edit here to update the palette |
| `SAMPLE` constant | Pre-loaded demo notes shown on open |
| `parseNotes(text)` | Rule-based parser — add new patterns here |
| `makeQ(term)` | Generates question text from a term |
| `downloadTxt()` | Exports cards as `.txt` |
| `downloadCsv()` | Exports cards as Anki-compatible `.csv` |
| `buildPrintCards()` | Builds the hidden print-only card grid |

---

## STLCC brand colors (March 2024 official guide)

| Token | Hex | Usage |
|---|---|---|
| Navy (PMS 654) | `#003A70` | Header, card fronts, primary buttons |
| Process Blue | `#0082CA` | Generate button, progress bar, outlines |
| Cyan (PMS 306) | `#00B3E3` | Accent (available, not currently used) |
| Background tint | `#EBF1F8` | Page background |

Font: **Source Sans Pro** (Google Fonts). Fallback: Helvetica, Arial.

---

## Parsing patterns (in order of priority)

1. `Term: Definition` — colon separator, term max 65 chars
2. `Term - Definition` / `Term – Def` / `Term — Def` — dash variants
3. `• item` / `* item` / `1. item` / `1) item` — bullets and numbered lists

ALL CAPS terms generate "Define: TERM" instead of "What is TERM?".

---

## Common tasks

**Add a new parsing pattern:** Edit `parseNotes()` in the `<script>` block. Follow the existing pattern: match → extract term + def → push to `out` array.

**Change sample notes:** Edit the `SAMPLE` constant at the top of the script.

**Add a new download format:** Add a function following the pattern of `downloadTxt()` or `downloadCsv()`, then add a button in the `.action-bar` div.

**Deploy:** Drop `flashcard-generator.html` anywhere — a web server, a shared drive, or email it directly. No configuration needed.

---

## Future ideas (not yet built)

- API-powered generation (Claude API) for smarter card extraction
- Subject-matter presets (Biology, History, Nursing, etc.)
- Spaced repetition scheduling
- Save/load deck from localStorage
