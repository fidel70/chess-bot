# CLAUDE.md — Chess Bot Project Guide

This document describes the codebase structure, development workflows, and conventions for AI assistants working on this project.

---

## Project Overview

A Python chess bot with a minimax search engine and PyQt5 GUI. The engine uses alpha-beta pruning, Zobrist hashing, transposition tables, and a material+positional evaluator. The GUI lets users input FEN positions and trigger engine analysis.

---

## Repository Structure

```
chess-bot/
├── main.py                      # Entry point stub (incomplete)
├── run-gui.py                   # Primary GUI launcher (172 lines)
├── requirements.txt             # Python dependencies
├── FENs.txt                     # Test positions in FEN notation
│
├── motor/                       # Chess engine
│   ├── __init__.py
│   ├── utils/
│   │   ├── constants.py         # Piece values and scoring constants
│   │   └── tables.py            # Piece-square tables (supplementary)
│   └── search/
│       ├── evaluator/
│       │   ├── material.py      # PRIMARY evaluator — fully implemented (471 lines)
│       │   ├── king_safety.py   # STUB — not yet implemented
│       │   ├── mobility.py      # STUB — not yet implemented
│       │   └── positional.py    # STUB — not yet implemented
│       └── minimax/
│           ├── minimaxengine.py     # PRIMARY engine — use this one (273 lines)
│           ├── minimaxenginev11.py  # Alternate version (archived)
│           ├── nuevo_minimax.py     # Another variant (archived)
│           ├── simple_chess_engine.py   # Simplified version
│           ├── minimal-chess-engine.py  # Minimal version
│           ├── zobrist_hash.py      # Zobrist hashing + transposition table (88 lines)
│           ├── move_ordering.py     # Move ordering stub
│           ├── test-engine.py       # Manual engine tests
│           ├── test-minimax.py      # Manual minimax tests
│           └── test-minimaxee00.py  # Additional manual tests
│
└── gui/
    ├── main_window.py           # Main window + LichessOpenings class (172 lines)
    ├── chess_board.py           # ChessBoard widget — 8×8 grid (43 lines)
    ├── chess-piece-handler.py   # Piece interaction handler
    ├── components/
    │   ├── __init__.py
    │   └── square.py            # Square + ChessPiece widgets (59 lines)
    └── resources/
        ├── pieces/              # SVG piece graphics (wK, wQ, wR, wB, wN, wP + black)
        └── sounds/              # move.mp3, move.wav
```

---

## How to Run

```bash
# Install dependencies
pip install -r requirements.txt
# Note: pygame is also required but not listed — install manually:
pip install pygame

# Launch the GUI (primary way to run)
python run-gui.py

# Run the engine headlessly (stub — incomplete)
python main.py
```

---

## Dependencies

| Package | Purpose |
|---------|---------|
| `chess >= 1.9.0` | Board representation, move generation, FEN parsing |
| `numpy >= 1.21.0` | Piece-square tables, Zobrist hash arrays |
| `PyQt5 >= 5.15.0` | GUI framework |
| `PyQt5-Qt5 >= 5.15.0` | Qt5 runtime |
| `PyQt5-sip >= 12.8.0` | PyQt5 C++ bindings |
| `pytest >= 7.0.0` | Test framework (installed, no config yet) |
| `pygame` | Move sound effects (not in requirements.txt — add if modifying GUI) |

---

## Engine Architecture

### Primary Engine: `motor/search/minimax/minimaxengine.py`

Class: `MinimaxEngine`

Key features:
- **Alpha-beta pruning** with minimax search
- **Iterative deepening** with aspiration windows
- **Transposition table** via Zobrist hashing (32MB default)
- **Killer moves** (2 slots per depth level)
- **History heuristic** table
- **Move ordering:** MVV-LVA captures → killer moves → history score → checks → promotions
- **SearchInfo dataclass** tracks: nodes, evaluations, time, depth, PV line

### Transposition Table: `motor/search/minimax/zobrist_hash.py`

- `ZobristHash`: numpy-based hash tables, fixed seed=42 for reproducibility
  - Tables for: pieces (7 types × 2 colors × 64 squares), side to move, castling rights, en passant
- `TranspositionTable`: caches positions with EXACT/ALPHA/BETA flags

### Evaluator: `motor/search/evaluator/material.py`

Class: `MaterialEvaluator`

Evaluation factors (all implemented):
- **Material:** piece values from `constants.py`
- **Piece-square tables:** separate middle-game and endgame tables, interpolated by game phase
- **Game phase:** calculated from non-pawn material remaining
- **Pawn structure:** doubled, isolated, backward, and passed pawns
- **Center control:** core 4 squares and extended 16-square region
- **King safety:** pawn shield evaluation, attacker counting
- **Mobility:** per-piece-type move counts with phase interpolation
- **Bishop pair bonus**
- **Rook bonuses:** open file and semi-open file

Score convention: **positive = white advantage, negative = black advantage**

### Constants: `motor/utils/constants.py`

```python
MATE_SCORE = 10000
PAWN = 100
KNIGHT = 320
BISHOP = 330
ROOK = 500
QUEEN = 900
KING = 20000
```

---

## GUI Architecture

### `run-gui.py` — Application launcher

Initializes `MaterialEvaluator`, `MinimaxEngine`, and `MainWindow`. Handles pygame mixer for sound.

### `gui/main_window.py` — `MainWindow(QMainWindow)`

Layout:
- **Left:** `ChessBoard` widget
- **Right panel:** move list, FEN input, depth control, engine info display, opening label

Also contains `LichessOpenings` class — fetches opening names from `explorer.lichess.ovh`.

### `gui/chess_board.py` — `ChessBoard(QWidget)`

- 8×8 grid of `Square` widgets
- Syncs with `chess.Board()` state
- Minimum size: 400×400px

### `gui/components/square.py`

- `Square(QWidget)`: single board square, alternating colors `#F0D9B5` (light) / `#B58863` (dark)
- `ChessPiece(QSvgWidget)`: loads SVG from `gui/resources/pieces/`, 45×45px

---

## Testing

No automated test suite is configured. Tests are run manually:

```bash
python motor/search/minimax/test-engine.py
python motor/search/minimax/test-minimax.py
python motor/search/minimax/test-minimaxee00.py
```

Test positions are available in `FENs.txt` (50+ positions in FEN notation).

To add formal pytest support, create `pytest.ini` at the project root and rename test files to follow `test_*.py` convention.

---

## Code Conventions

### Language

- **Code:** English for identifiers (mostly)
- **Comments/docstrings:** Spanish (project originated in Spanish)
- **Mixed usage is common** — do not enforce one language over the other without reason

### Style

- PEP-8 generally followed; no linter is configured
- Type hints used in engine code (`Optional`, `Tuple`, `List`, `Dict`)
- No formatter (black/isort) is configured

### Architecture Conventions

- `motor/` and `gui/` are separate concerns — do not mix them
- The evaluator is a pluggable component passed to `MinimaxEngine` at construction
- **Use `minimaxengine.py` as the canonical engine** — the other minimax files (`minimaxenginev11.py`, `nuevo_minimax.py`, etc.) are archived experiments

### Important: Multiple Engine Versions

There are ~13 minimax engine files in `motor/search/minimax/`. Only `minimaxengine.py` is actively used. The others are retained for reference. When making engine improvements, **edit `minimaxengine.py`** unless explicitly told otherwise.

---

## What Is Implemented vs. Stubbed

| Component | Status |
|-----------|--------|
| Minimax + alpha-beta | Done |
| Iterative deepening + aspiration windows | Done |
| Transposition table | Done |
| Move ordering (MVV-LVA, killers, history) | Done |
| Material evaluation | Done |
| Piece-square tables (MG + EG) | Done |
| Pawn structure evaluation | Done |
| King safety evaluation | Done (in `material.py`) |
| Mobility evaluation | Done (in `material.py`) |
| `king_safety.py` module | Stub only |
| `mobility.py` module | Stub only |
| `positional.py` module | Stub only |
| PyQt5 GUI board display | Done |
| FEN input + engine analysis | Done |
| Drag & drop piece movement | Not implemented |
| Move history display | Not implemented |
| Time management | Not implemented |
| Opening book | Not implemented (Lichess API fetch exists) |
| Endgame tables | Not implemented |
| PGN save/load | Not implemented |

---

## Known Issues (from project notes)

1. Material evaluation constants may need recalibration for stronger play
2. GUI lacks drag & drop — pieces cannot be moved interactively
3. No time management in the engine
4. `main.py` is a stub — running it does nothing useful

---

## Development Branch

Current feature branch: `claude/claude-md-mmmihdbu1pksj32r-mUajF`

Push with:
```bash
git push -u origin claude/claude-md-mmmihdbu1pksj32r-mUajF
```
