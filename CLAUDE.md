# CLAUDE.md — Chess Bot Project Guide

This file provides context for AI assistants working on this repository.

## Project Overview

A Python chess engine with a PyQt5 GUI. The project includes:
- A minimax search engine with alpha-beta pruning
- A material + positional evaluator
- An interactive GUI with SVG pieces, sound effects, and Lichess opening integration

## Repository Structure

```
chess-bot/
├── motor/                          # Chess engine core
│   ├── __init__.py
│   ├── search/
│   │   ├── evaluator/
│   │   │   ├── material.py         # Main evaluator (piece-square tables, pawn structure, king safety)
│   │   │   ├── king_safety.py      # Stub — not implemented
│   │   │   ├── positional.py       # Stub — not implemented
│   │   │   └── mobility.py         # Stub — not implemented
│   │   └── minimax/
│   │       ├── minimaxengine.py    # Primary engine (alpha-beta, iterative deepening, transposition table)
│   │       ├── simple_chess_engine.py  # Simplified variant for quick testing
│   │       ├── zobrist_hash.py     # Zobrist hashing + transposition table
│   │       ├── nuevo_minimax.py    # Experimental variant
│   │       └── [20+ experimental variants]
│   └── utils/
│       ├── constants.py            # Piece values and score constants
│       └── tables.py               # Placeholder for evaluation tables
├── gui/
│   ├── __init__.py
│   ├── main_window.py              # Main window (advanced version)
│   ├── chess_board.py              # 8x8 board widget using Square components
│   ├── chess-piece-handler.py      # Piece handling logic
│   └── components/
│       ├── __init__.py
│       └── square.py               # Square and ChessPiece widgets
├── gui/resources/
│   ├── pieces/                     # 12 SVG files: wK wQ wR wB wN wP bK bQ bR bB bN bP
│   └── sounds/                     # move.mp3, move.wav
├── chess_gui_v_10.py               # Primary GUI runner (most complete, ~27KB)
├── run-gui.py                      # Alternate GUI entry point
├── main.py                         # Entry point stub (incomplete)
├── requirements.txt
├── FENs.txt                        # Test FEN positions
├── README.md
├── chess-documentation.md
├── chess-engine-progress.md
├── chess-progress.md
├── gui-setup-doc.md
└── progress-report06122024.md
```

> **Note:** The root directory contains 35+ experimental/fix scripts (`fix-*.py`, `cambios*.py`, etc.) from iterative development. These are mostly debugging artifacts and not part of the canonical source.

## Running the Project

```bash
# Install dependencies
pip install -r requirements.txt

# Run the GUI (primary entry point)
python chess_gui_v_10.py

# Or via the alternate runner
python run-gui.py
```

## Dependencies

| Package | Purpose |
|---------|---------|
| `chess >= 1.9.0` | Game logic, board representation, legal move generation |
| `PyQt5 >= 5.15.0` | GUI framework |
| `numpy >= 1.21.0` | Piece-square table operations |
| `pytest >= 7.0.0` | Testing |
| `pygame` | Audio (move sound effects) |
| `requests` | Lichess opening database API |

## Engine Architecture

### Search (`motor/search/minimax/minimaxengine.py`)

- **Algorithm:** Alpha-beta minimax with iterative deepening
- **Move ordering:** MVV-LVA (captures), killer moves, history heuristic
- **Transposition table:** Zobrist hashing (`zobrist_hash.py`)
- **Aspiration windows:** Used for search optimization at higher depths

Key classes:
- `MinimaxEngine` — main search class; call `get_best_move(board, depth)` to get the best move
- `SearchInfo` (dataclass) — tracks nodes searched, time, depth

### Evaluation (`motor/search/evaluator/material.py`)

- **Game phase detection:** Interpolates between midgame and endgame evaluation
- **Piece-square tables:** 8x8 numpy arrays for each piece type (midgame + endgame variants)
- **Pawn structure:** Doubled, isolated, passed, backward pawn detection
- **King safety:** Pawn shield analysis
- **Mobility:** Bonus for available moves
- **Center control:** Bonus for controlling central squares
- **Bishop pair:** Bonus for keeping both bishops

Key class: `MaterialEvaluator` — call `evaluate(board)` → returns centipawn score from the perspective of the side to move.

### Constants (`motor/utils/constants.py`)

```python
MATE_SCORE = 10000
DRAW_SCORE = 0
PAWN_VALUE = 100
KNIGHT_VALUE = 320
BISHOP_VALUE = 330
ROOK_VALUE = 500
QUEEN_VALUE = 900
KING_VALUE = 20000
```

### Transposition Table (`motor/search/minimax/zobrist_hash.py`)

- `ZobristHash` — generates consistent position hashes
- `TranspositionTable` — stores `(eval, depth, flag, best_move)` per position hash
- Flags: `EXACT`, `ALPHA` (upper bound), `BETA` (lower bound)

## GUI Architecture

### Primary GUI (`chess_gui_v_10.py`)

Main components (all in one file):
- `MainWindow` — top-level window with menu bar and status bar
- `ChessBoard` — 8x8 interactive board widget
- `MoveList` — scrollable game history panel
- `EngineControls` — depth slider, analysis button, info display
- `LichessOpenings` — queries Lichess opening database via `requests`

Board squares use `#F0D9B5` (light) and `#B58863` (dark) colors. Pieces are 45×45px SVG files loaded from `gui/resources/pieces/`.

### Component Library (`gui/`)

- `chess_board.py` — `ChessBoard` widget; call `update_board(board)` to refresh from a `chess.Board`
- `square.py` — `Square` (50×50px min) and `ChessPiece` (SVG display) widgets

## Code Conventions

### Naming
- **Classes:** `CamelCase` — `MinimaxEngine`, `MaterialEvaluator`, `ChessBoard`
- **Methods/functions:** `snake_case` — `evaluate()`, `_order_moves()`, `get_best_move()`
- **Private methods:** prefix with `_` — `_evaluate_pawn_structure()`, `_get_game_phase()`
- **Constants:** `UPPER_CASE` — `MATE_SCORE`, `PAWN_VALUE`

### Imports & Path Management

Engine files use explicit `sys.path` manipulation to resolve project root:

```python
import os, sys
project_root = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
sys.path.append(project_root)
```

Always use this pattern when adding new engine files in subdirectories.

### Type Hints

Newer code uses type hints. Follow this pattern in new code:

```python
from typing import Optional, Tuple, List
import chess

def get_best_move(self, board: chess.Board, depth: int) -> Optional[chess.Move]:
    ...
```

### Language

Source code and variable names are in English. Some comments and older documentation are in Spanish — this is expected and acceptable.

## Testing

Test files live in `motor/search/minimax/`:
- `test-engine.py`
- `test-minimax.py`
- `test-minimaxee00.py`

Run tests with:
```bash
pytest motor/search/minimax/test-*.py -v
```

FEN positions for testing are in `FENs.txt`. Use `chess.Board(fen)` to load them.

> Tests are exploratory — there is no formal test suite. When adding features, add corresponding test cases.

## Known Issues & Incomplete Areas

| Area | Status | Notes |
|------|--------|-------|
| `king_safety.py` | Stub | Not implemented; `material.py` has its own king safety logic |
| `positional.py` | Stub | Not implemented |
| `mobility.py` | Stub | Not implemented; `material.py` includes mobility bonuses |
| Move ordering | Incomplete | Engine sometimes misses obvious captures |
| Drag & drop | Missing | Pieces cannot be dragged; click-to-move only |
| `main.py` | Stub | Does not launch the GUI |

## Development Workflow

1. **Active source files:** `minimaxengine.py`, `material.py`, `chess_gui_v_10.py`
2. **Do not modify** the 35+ experimental root-level scripts unless specifically asked
3. **Engine changes:** modify files under `motor/`; re-run test files to validate
4. **GUI changes:** modify `chess_gui_v_10.py` or the `gui/` components
5. **New evaluator features:** add to `material.py` or implement the stub evaluator files in `motor/search/evaluator/`

## Git

- **Main branch:** `master`
- The repository has a single initial commit ("Primer commit: Proyecto de ajedrez autómata")
- Development branches follow the `claude/<session-id>` pattern for AI-assisted work
