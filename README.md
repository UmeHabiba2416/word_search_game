# Word Search Game

A terminal-based C++ Word Search puzzle game and a fully interactive browser-based frontend, both built from the same set of improvements over a basic grid generator.

---

## Features

### C++ Terminal Game
- **8-direction word placement** — horizontal, vertical, all four diagonals, and their reverses
- **3 difficulty levels** — Easy (10×10), Medium (13×13, 3-minute timer), Hard (15×15, 2-minute timer)
- **Custom word input** — supply your own words at runtime; validated to 3–12 letters
- **ANSI colour highlighting** — each found word lights up in a distinct colour in the grid
- **Hint system** — reveals the first letter of a random unfound word (costs 20 pts)
- **Scoring** — points = word length × 10 × difficulty multiplier; time bonus on win
- **High-score leaderboard** — persisted to `wordsearch_scores.txt`, top 10 shown after each game

### HTML Frontend (`index.html`)
- Live interactive grid rendered in the browser — click and drag to select words
- Same 3 difficulty levels with a countdown timer bar
- Colour-coded word list and grid highlights
- Custom word textarea — comma-separated input builds a new puzzle instantly
- Hint button and score tracker
- Win/lose modal with final score and time bonus
- Full touch/mobile support

---

## Project Structure

```
.
├── WordSearch.cpp       # Full C++ terminal game
├── index.html           # Self-contained browser frontend
└── wordsearch_scores.txt  # Auto-created on first play (C++ only)
```

---

## Building & Running (C++)

### Requirements
- Any C++11-compatible compiler: `g++`, `clang++`, or MSVC

### Linux / macOS
```bash
g++ -std=c++11 -O2 -o wordsearch WordSearch.cpp
./wordsearch
```

### Windows (MinGW)
```bash
g++ -std=c++11 -O2 -o wordsearch.exe WordSearch.cpp
wordsearch.exe
```

### Windows (MSVC)
```bash
cl /EHsc /std:c++11 WordSearch.cpp /Fe:wordsearch.exe
wordsearch.exe
```

> **ANSI colours** require a terminal that supports escape codes.  
> On Windows, use Windows Terminal or enable Virtual Terminal Processing.

---

## Running the Frontend

No build step needed — open `index.html` directly in any modern browser:

```bash
# Linux / macOS
open index.html          # macOS
xdg-open index.html      # Linux

# Or just drag the file into Chrome / Firefox / Edge
```

---

## Gameplay (C++ Terminal)

```
╔══════════════════════════╗
║   C++ WORD SEARCH GAME   ║
╚══════════════════════════╝

  1. Play
  2. High Scores
  3. Quit
```

1. Choose a difficulty (Easy / Medium / Hard)
2. Optionally enter custom words (space-separated, 3–12 letters)
3. The grid is displayed — type a word and press Enter to guess
4. Type `hint` for a hint (−20 pts) or `quit` to exit early

---

## Scoring

| Action | Points |
|---|---|
| Find a word | length × 10 × difficulty multiplier |
| Time remaining (win only) | seconds left × 5 |
| Use a hint | −20 |

**Difficulty multipliers:** Easy = ×1 · Medium = ×2 · Hard = ×3

---

## Improvements Over Original Code

| Original | Improved |
|---|---|
| 4 directions only | 8 directions (all diagonals + reverse) |
| Single fixed grid size (12×12) | 3 sizes tied to difficulty (10, 13, 15) |
| No timer | Countdown timer on Medium and Hard |
| No scoring | Full scoring + time bonus |
| No user interaction | Type-to-guess + hint command |
| Random fill only | ANSI colour highlights on found words |
| No persistence | High-score file leaderboard |
| Hardcoded words | Custom word input at runtime |

---

## License

MIT — free to use, modify, and distribute.
