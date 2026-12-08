# Nonogram solver

A Python solver for [nonograms](https://en.wikipedia.org/wiki/Nonogram) (also called Griddlers or Paint by Numbers):
logic puzzles where you paint cells in a grid so that the painted blocks in each row and column match the given clues.

## How it works

1. Reads the puzzle size and the row and column clues from a text file.
2. Paints the cells that must be filled in any case, where a block is long enough to overlap with itself
   in every possible position.
3. Generates all possible ways to paint each row and column that match its clues.
4. Repeats until the grid stops changing:
   - if a cell has the same value in every remaining possibility of its row or column, it is fixed in the grid,
   - possibilities that conflict with the cells already fixed are removed.
5. Prints the picture and checks it against all the clues.

The solver works with NumPy arrays: one matrix for the grid and, for every line, a 2D array of its
remaining possibilities (one row per possibility).

## Run

```bash
pip install numpy
python main.py
```

The input file is set in `main.py` (`input_file = "instruction3.txt"`).

## Input format

```
rows 15
3,3
9
...

columns 15
2,1
...
```

`rows N` and `columns N` give the grid size. Each of the following N lines holds the clues of one row
(or column), separated by commas. Rows are listed top to bottom and columns left to right.

## Example puzzles

| File | Rows × columns |
|---|---|
| `instruction1.txt` | 15 × 15 |
| `instruction2.txt` | 15 × 20 |
| `instruction3.txt` | 20 × 20 |
| `instruction4.txt` | 25 × 50 |
| `instruction5.txt` | 40 × 25 |

The solver generates every possibility for every line up front, so the larger puzzles
(`instruction4.txt`, `instruction5.txt`) need a lot of time and memory.
