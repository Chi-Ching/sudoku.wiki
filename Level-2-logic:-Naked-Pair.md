Level 2 logic looks for existent of pairs, triples, etc. in a single group, such that the possibility of the other cells in the group can be removed.

Properties:
* Hidden Pair method remove possibilities, and do not directly confirm the number of a cell.
* It targets any of the 27 constraint group
* It requires reading multiple numbers at the same time

Example:

    A: 12...
    B: 12...
    C: .234.
    D: ..345
    E: ..345

The example shows a group with 5 cells (ABCDE), showing the possibility of each cell. Note that none of the cell can be marked directly based on current possibility.

Level 2 logic firstly look for any pairs that shared the same possibility, for example A & B. When found, it can be concluded that all the other cells in the group (C, D, E) can never be mapped to 1 & 2, otherwise either A or B would result in no possibility to map to eventually.

Since Cell C has possibility for 2, it is being removed. Result possibility for the group become:

    A: 12...
    B: 12...
    C: ..34.
    D: ..345
    E: ..345

Then Level 2 logic look for triples of cells. Ideally all cells of the triples shared same possibility, so that we can make the same conclusion, but it is not necessary. All it is needed is the union of the possibility of the 3 cells produced exactly 3 possibilities. For example:

    A: 12...
    B: 1.3..
    C: .23..
    D: ..345
    E: ...45

The Union of Cells A,B,C produced possibilities of 1,2,3 which has the size of 3, and as a result, the possibility of other cells like D can be removed. Result:

    A: 12...
    B: 1.3..
    C: .23..
    D: ...45
    E: ...45

Level 2 logic continues for higher order of subset up to the size of the group minus one. 

One of the additional bonus from doing Level 2 logic is that when the subgroup is identified, they can form disjointed subsets of groups, which is necessary for higher Level logic.