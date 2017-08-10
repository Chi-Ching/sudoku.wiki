Level 1 logic is the simplest way to do sudoku, which is derived from the Sudoku constraint itself.

A cell is marked directly and permanently if all of the other 8 choices appear on the same row, column and square, forcing it the only available choice to be filled.

When combined with higher level logic, which would remove possibility of a cell, a cell is marked also when it is determined that all the other 8 choices cannot be marked in that cell.

