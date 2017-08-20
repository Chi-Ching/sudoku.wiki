Groups are a defined set of Cells that shared a constraints.

In Sudoku, there are 9 row groups, 9 column groups and 9 square groups.

## Possibility Matrix

Possibility Matrix is a list of [Possibility Map](https://github.com/Chi-Ching/sudoku/wiki/Cells#possibility-map), showing choices of numbers for cells within a group.

For Simplicity, possibility matrix shows only empty cells. Since the number of choices always equals to the number of empty cells, the matrix is always square.

Example:

    A: 12...
    B: 1.3..
    C: .23..
    D: ...45
    E: ...45

The examples shows 5 empty cells (ABCDE) and their possible choices of number.