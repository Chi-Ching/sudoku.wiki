# Level 2 logic - Hidden Pairs

Properties:
* Hidden Pair method remove possibilities, and do not directly confirm the number of a cell.
* It targets any of the 27 constraint group
* It requires reading multiple numbers at the same time

Example:

    A: 1234.
    B: 123.5
    C: ..34.
    D: ..345
    E: ..345

The examples shows the possibility matrix of a group with 5 unsolved cells. Observe that the number "1" and "2" can appear only for cells A and B, all the other possibilities can then be removed from these cells.

    A: 12...
    B: 12...
    C: ..34.
    D: ..345
    E: ..345

Programmatically, Hidden Pairs operates much like Naked Pairs such that the possibility matrix is being transposed. Instead of searching for linked rows, we are instead looking for linked columns. In fact, for the same example above, using naked triples for cells C,D,E can also deduce the same result.