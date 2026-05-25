# Plan: STLCC Flashcard Generator — Prototype

## Context
Yulia (STLCC librarian) wants a flashcard generator tool to pitch to library administration as a student study aid. Students paste or upload their notes; the tool parses them locally and generates a deck of Q&A flashcards. No API key, no server, no login — works instantly in any browser. Perfect for a live admin demo.

---

## Delivery
**Single HTML file** — `flashcard-generator.html`
No build step, no dependencies, no server. Open and demo immediately.

---

## Features

### 1. Notes Input
- Large **textarea** for paste-in text — pre-loaded with sample study notes so the demo works immediately on open
- **Upload .txt file** button — reads file contents into the textarea
- Word count display
- "Clear" button

### 2. Rule-Based Flashcard Generation
Pure JavaScript, no API. Detects common note-taking patterns:

| Pattern | Example input | Generated card |
|---|---|---|
| `Term: Definition` | `Photosynthesis: process by which plants...` | Q: What is Photosynthesis? / A: process by which plants... |
| `Term - Definition` | `Osmosis - movement of water across...` | Q: What is Osmosis? / A: movement of water across... |
| `Term — Definition` | same with em-dash | same |
| Bullet/numbered list items | `• The mitochondria is the powerhouse` | Q: What does this concept describe? / A: The mitochondria... |
| ALL CAPS term | `HOMEOSTASIS: the tendency of organisms...` | Q: Define HOMEOSTASIS / A: the tendency of... |

### 3. Flashcard Study Mode
- **Flip card animation** (CSS 3D transform) — click card to reveal answer
- **Prev / Next** navigation buttons + keyboard arrow keys (Space/Enter to flip)
- **Card counter** (e.g., "Card 3 of 10")
- **Shuffle** button — randomizes deck order
- **"Got it / Still learning"** buttons — marks cards; progress bar fills as cards are mastered
- **Restart** button — resets all marks

### 4. Download & Export
- **Download .txt** — numbered Q&A pairs, human-readable
- **Download for Anki (.csv)** — two-column CSV, importable directly into Anki
- **Print** button — CSS print styles render all cards in a clean 2-column grid, no UI chrome

---

## Design — STLCC official brand (March 2024 guide)
- **Primary navy** `#003A70` (PMS 654) — header, buttons, card fronts
- **Process Blue** `#0082CA` — generate button, links, progress bar fill
- **Background** `#EBF1F8` — page background tint
- **Font:** Source Sans Pro via Google Fonts (STLCC primary typeface) + Helvetica/Arial fallback
- **Layout:** Two-panel — left: input; right: deck (hidden until generated)
- Mobile: single-column stacked

---

## Verification
1. Open `flashcard-generator.html` — sample notes pre-loaded, no setup needed
2. Click "Generate Flashcards" → cards appear instantly (no network required)
3. Click card to flip; navigate with Prev/Next buttons or arrow keys
4. Mark cards with Got it / Still learning → progress bar updates
5. Upload a `.txt` file → notes replace sample text → generate new deck
6. Download .txt → numbered Q&A file saved locally
7. Download for Anki → .csv opens correctly in Anki import
8. Click Print → clean 2-column card layout, no UI chrome visible
