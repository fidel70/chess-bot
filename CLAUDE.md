# CLAUDE.md — Chess Bot (Motor de Ajedrez)

AI assistant reference for the `chess-bot` Python chess engine project.

---

## Project Overview

A Python chess engine with a PyQt5 GUI built by fidel70. The engine targets ~2000 ELO playing strength through classical alpha-beta search with modern heuristics. The project code mixes Spanish and English (comments/variable names lean Spanish; class/method names are English).

---

## Repository Structure

```
chess-bot/
├── motor/                          # Core chess engine
│   ├── search/
│   │   ├── evaluator/
│   │   │   └── material.py         # Main position evaluator (MaterialEvaluator)
│   │   └── minimax/
│   │       ├── minimaxengine.py    # Search algorithm (MinimaxEngine)
│   │       └── zobrist_hash.py     # ZobristHash + TranspositionTable
│   └── utils/
│       ├── constants.py
│       └── tables.py               # (stub)
│
├── gui/                            # PyQt5 GUI components
│   ├── chess_board.py              # ChessBoard widget (8x8 grid)
│   ├── components/
│   │   └── square.py               # Square widget with SVG piece rendering
│   └── resources/
│       ├── pieces/                 # 12 SVG piece images (wK, wQ, wR, wB, wN, wP, bK…)
│       └── sounds/                 # move.mp3, move.wav
│
├── run-gui.py                      # PRIMARY GUI entry point — run this to launch
├── main.py                         # Minimal engine-only entry point (stub)
├── chess_gui_v_10.py               # Alternate full-featured GUI variant (723 lines)
│
├── requirements.txt
├── README.md
├── FENs.txt                        # Test FEN positions
└── [many helper/fixer scripts]     # Development iteration artifacts — mostly safe to ignore
```

> **Note:** The root directory contains 40+ one-off helper scripts (`fix-*.py`, `cambios*.py`, `gui-fixer.py`, etc.) from iterative development. They are not part of the main codebase and should generally be ignored.

---

## Dependencies

```
chess>=1.9.0          # python-chess: board representation, move generation, FEN/PGN
numpy>=1.21.0         # Zobrist hash random key arrays, piece-square table operations
pytest>=7.0.0         # Test runner
PyQt5>=5.15.0         # GUI framework
PyQt5-Qt5>=5.15.0
PyQt5-sip>=12.8.0
pygame                # Sound playback (imported in run-gui.py, not in requirements.txt)
requests              # Lichess opening explorer API (used in run-gui.py)
```

Install: `pip install -r requirements.txt`

Run GUI: `python run-gui.py`

---

## Engine Architecture

### `MaterialEvaluator` (`motor/search/evaluator/material.py`)

The sole concrete evaluator. `evaluate(board) -> float` returns a score in **centipawns** from the perspective of the side to move (positive = better for the current player).

**Internal flow:**
1. `_get_game_phase(board)` — returns `float` 0.0 (opening/midgame) → 1.0 (endgame), based on non-pawn material remaining
2. `_evaluate_material_and_position` — tapered piece values + piece-square tables (separate midgame/endgame tables for all 6 piece types); bishop pair bonus
3. `_evaluate_pawn_structure` — doubled/isolated/backward pawn penalties, passed pawn bonuses (all scaled for central files)
4. `_evaluate_mobility` — legal move count per piece × phase-weighted bonus; rook open/semi-open file bonus
5. `_evaluate_center_control` — occupancy + attack bonuses for central (e4/d4/e5/d5) and extended center squares
6. `_evaluate_king_safety` — pawn shield scoring, attack penalty, exposed king penalty (only active when `game_phase < 0.8`)

**Key constants** (all in centipawns):
- Piece values (midgame): Pawn=100, Knight=325, Bishop=335, Rook=500, Queen=975, King=20000
- Piece values (endgame): Pawn=145, Knight=315, Bishop=325, Rook=550, Queen=1000
- Bishop pair bonus: 50 (scaled by game phase)
- Doubled pawn penalty: -30; Isolated: -40; Backward: -20
- Passed pawn bonus by rank: `[0, 20, 40, 60, 100, 150, 200, 0]`

---

### `MinimaxEngine` (`motor/search/minimax/minimaxengine.py`)

**Constructor:** `MinimaxEngine(evaluator, depth=3, tt_size_mb=32)`

**Public API:**
- `search(board, time_limit=None) -> (chess.Move, float)` — returns best move and evaluation

**Search algorithm:** Negamax (always maximizing the negative of the opponent's score).

**Iterative deepening** from depth 1 → `max_depth`, with dynamic aspiration windows from depth 2 onward:
```python
window_size = 30 + abs(best_value) * 0.1
```

**`_minimax(board, depth, alpha, beta, maximizing)`** — recursive negamax with:
- Transposition table probe at entry (returns early on EXACT/ALPHA/BETA hits)
- **Null move pruning:** reduction `R=3` if `depth>6`, else `R=2`; skipped if in check
- **Late Move Reduction (LMR):** applied when `i>=4`, `depth>=3`, non-capture, non-check; re-searches at full depth if LMR move exceeds alpha
- Killer move updates on cutoff (non-capture moves only)
- History table update on beta cutoff: `depth * depth` points
- TT store with EXACT/ALPHA/BETA flag classification

**`_quiescence_search(board, alpha, beta)`** — searches captures and queen promotions only; stand-pat pruning against beta.

**Move ordering priority** (highest to lowest):
1. TT move: +10000
2. MVV-LVA captures: `victim.piece_type * 10 - attacker.piece_type`
3. Killer moves: +90
4. History heuristic: capped at +50
5. Queen promotion: +800; other promotions: +300
6. Check-giving moves: +50

---

### `ZobristHash` + `TranspositionTable` (`motor/search/minimax/zobrist_hash.py`)

- `ZobristHash(seed=42)` — deterministic random keys for piece/color/square, side to move, castling rights (16 combinations), en passant square
- `compute_hash(board) -> np.uint64` — full board hash via XOR
- `TranspositionTable(size_mb=32)` — dict-based table; evicts oldest entry when full (no age-based replacement yet)
- Entry format: `(value: float, depth: int, flag: int, best_move: Optional[chess.Move])`
- Flags: `EXACT=0`, `ALPHA=1`, `BETA=2`

---

## GUI Architecture

### `run-gui.py` (primary launcher)

Uses PyQt5 + pygame for sound. Layout:
- `MainWindow` — top-level window with menu bar, board (left 2/3), control panel (right 1/3)
- `ChessBoard` — wraps `chess.Board`; emits `move_made` signal; handles `goto_position`
- `MoveList` — scrollable move history; emits `move_selected` on click
- `EngineControls` — depth spinner, FEN input, "Set Position" / "Analyze" buttons, opening label, analysis info text

**Menu bar items** (Spanish): Archivo (Nueva Partida, Cargar/Guardar PGN, Salir), Motor (Iniciar/Detener Análisis, Configuración)

**Opening book:** `LichessOpenings` class queries `https://explorer.lichess.ovh/masters` with rate limiting.

**Engine integration:** `analyze_position()` calls `engine.search(board)`, plays move sound, then completes the move after a 1500ms delay via `QTimer.singleShot`.

### `gui/components/square.py`

`Square(QWidget)` — renders a board square with piece SVG. Piece images loaded from `gui/resources/pieces/` using filenames like `wK.svg`, `bQ.svg`, etc.

---

## Module Import Paths

The engine modules use path-relative imports. When running from project root:

```python
# In minimaxengine.py (runs from motor/search/minimax/):
sys.path.append(project_root)  # project_root = motor/search/
from evaluator.material import MaterialEvaluator
from minimax.zobrist_hash import ZobristHash, TranspositionTable

# In run-gui.py (runs from project root):
from engine.search.evaluator.material import MaterialEvaluator
from engine.search.minimax import MinimaxEngine
```

> **Warning:** `run-gui.py` imports from `engine.*` but the directory is named `motor/`. This is a known inconsistency — the GUI may need path adjustments or the directory may have been renamed in some versions.

---

## Testing

Test files live alongside the source they test:

```
motor/search/minimax/test-minimax.py        # Basic minimax correctness
motor/search/minimax/test-engine.py         # Engine integration tests (101 lines)
motor/search/minimax/test-minimaxee00.py    # Position evaluation tests
```

Run all tests:
```bash
pytest motor/
```

Run specific test:
```bash
pytest motor/search/minimax/test-engine.py -v
```

Test FEN positions for manual testing are in `FENs.txt`.

---

## Known Issues & Active Development

From `chess-engine-progress.md` and `progress-report06122024.md`:

1. **Tactical blindness** — The engine sometimes misses obvious captures (e.g., prefers a quiet move over a free piece capture). The MVV-LVA system or move ordering has a bug.
2. **Killer moves** — The killer move system may not be functioning optimally.
3. **Null move pruning asymmetry** — The null move check currently has asymmetric logic for `maximizing` vs `not maximizing` that may cause incorrect pruning.
4. **Import path mismatch** — `run-gui.py` uses `engine.*` imports while the package directory is named `motor/`.
5. **`pygame` not in requirements.txt** — `run-gui.py` depends on pygame for sound but it's missing from requirements.

---

## Development Conventions

- **Language:** Python 3.x; comments and variable names in Spanish, class/method names in English
- **Evaluation scores:** Always in centipawns; positive = good for side to move
- **Board representation:** Uses `python-chess` (`chess.Board`); never reimplement move generation — use `board.legal_moves`, `board.push()`, `board.pop()`
- **Evaluation perspective:** `MaterialEvaluator.evaluate()` returns from White's perspective internally, then flips sign based on `board.turn` before returning. The search layer uses negamax (always negate when switching sides).
- **Type hints:** Used consistently via `typing` module; keep them when adding new functions
- **No CI/CD:** Manual testing only; no GitHub Actions or other pipeline configured

---

## Score Interpretation

| Range | Meaning |
|-------|---------|
| 0 | Equal position |
| +100 | ~1 pawn advantage |
| +20000 | Checkmate (MATE_SCORE constant) |
| Negative | Worse for side to move |

Mate scores are depth-adjusted: `return -MATE_SCORE + depth` so the engine prefers shorter mates.
