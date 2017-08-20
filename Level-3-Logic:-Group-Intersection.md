Properties:

* It removes possibilities, and do not directly confirm the number of a cell.
* It focuses on Square-Row and Square-Column intersection.
* It focus on one number at a time.

Before discussing Square-Row and Square-Column intersection, it is easier to discuss Column-Row Intersection, which is always a single cell. When that cell is filled, the possibility of that number on the other cells from the same row and column would be removed (also for the square, of course).

...


## Chains

In real situation, it can be seen that this particular skills can be chained together to deduce deeper logic. Example:

    2.X|.X.|...
    XX.|XXX|..X
    X.X|.X.|X..
    ---+---+---
    ...|...|...
    .X.|.?.|..X
    ...|...|...
    ---+---+---
    .X.|...|..X
    .X.|.X.|..X
    .XX|.X.|XXX

Guess what is the number to be filled on the "?" cell? If you try to explain how, you can see how the Group Intersection skills are chained. (You may also need X-Wing method) 

