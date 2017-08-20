Cells are the location where a number to be placed.

In Sudoku, the cells are arranged in a 9x9 grid.

Cell can be given, filled or empty.

Given Cell is part of the question. Initially all the other cells are empty, and it is up to the player to fill the cells in a logical manner.

## Possibility Map

When a cell is not yet filled, a possibility map is maintained for the cell which indicate possible choice for that cell. Initially a cell allows all possibility but the choices would be removed due to constraints (Level one rule) or deduced rules (Level two rules or above).

Example of possibility map:

    A: 123...789

In the example, "A" is the name of the cell, numbers showing the possible choice(s) of the cell and "." is the placeholder for impossible choice(s).

Programmatically, a possibility map is stored as a bitmap. For sudoku, it is usually stored as an unsigned short (16-bit) integer.

When an empty cell has only one possibility, the only choice would be filled to the cell.
