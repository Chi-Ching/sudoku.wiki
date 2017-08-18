# X-Wing.

Properties:
* The X-Wing method remove possibilities, and do not directly confirm the number of a cell.
* It focus on one number at a time.
* We compares pattern between rows, and if found, possibilities of some columns are removed.
* We compares pattern between columns, and if found, possibilities of some rows are removed.

Example:

    A: ..2|...|..2
    B: .2.|...|.2.
    C: ...|.22|...
       ---+---+---
    D: .2.|...|.2.
    E: ...|.22|..2
    F: 2..|...|2.2
       ---+---+---
    G: 2..|...|.22
    H: ..2|222|2..
    I: .22|..2|222

The above shows a possibility map by showing only number "2".
X-Wing starts with observing any unsolved rows for that number, and look for rows with exactly 2 possibilities.
Then, for those rows, see if there exist a pair of rows with identical pair of possibility, like Row B and D in the example.
It can be easily concluded that there are only 2 possible outcomes, either pair (B2, D8) or (B8, D2) would contains number "2". We cannot deduce which pair would be the solution but we now have insight for Column 2 and 8. We can have all the other possibility from Column 2 and 8 removed.

    A: .X2|...|.X2
    B: .2.|...|.2.
    C: .X.|.22|.X.
       ---+---+---
    D: .X.|...|.X.
    E: .X.|.22|.X2
    F: 2X.|...|2X2
       ---+---+---
    G: 2X.|...|.X2
    H: .X2|222|2..
    I: .X2|..2|2X2

The affected cells are marked "X", which can have possibility of "2" removed.

We can then repeat the process for all columns.
* Look for columns with 2 possibilities of the target number
* Look for 2 columns with identical 2 possibilities of the target number
* If found, the rows of the found pair can have their possibilities removed.

## Generalisation of the X-Wing

Similar logic can be applied for rows and columns having 3 or above possibilities of the same number. We starts off with any rows of a target number, and it got n possibilities on that row. We would then look for a total of n rows, having exactly identical n possibility for that target number. If found, the columns with those possibilities can be removed for the other rows. Repeat the process for all columns.