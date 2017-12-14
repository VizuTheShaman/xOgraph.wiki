Normal (sized) hexes are displayed on a flat topped hexagonal grid this means that the tiles are placed like this:

<img src="https://www.pelennapatchworks.co.uk/user/products/large/paper%20hexagons.jpg" width="48">

These hexes are accessed via simple coordinate system (column, row). With the top-left hexagon being at coordinate (0,0) and the column and row number increasing as you move to the right and/or down.
## Depth & Shifts
The user is able to split a hex into smaller hexes. This means that 7 smaller hexes are created at a lower *depth*. The depth represents the amount of hexes above the hex, so the normal sized hexes are on depth 0, while a smaller hex that was created by splitting the normal sized hex would be at depth 1. When a hex at depth *n* is split into 7 smaller hexes, the depth of the 7 smaller hexes will be *n+1*. When a hex is split into 7 smaller hexes, the smaller hexes are called its *children* and the hex that is used to create a smaller hex is referred to as the smaller hex' *parent*.

### Shifts
While the normal sized hexes are stored in a grid, the smaller hexes are not; they are accessed through a combination of the coordinate of their parent and a *shift*. A shift represents at which of the 7 children the position is. 
There are 7 shifts:

0. the **null** shift (also sometimes referred to as *body*)
1. the *left arm*
2. the *left leg*
3. the *bottom*
4. the *right leg*
5. the *right arm*
6. the *head*

When a child is split into 7 children, the children use a coordinate that is a combination of their shift and th coordinate of their parent.