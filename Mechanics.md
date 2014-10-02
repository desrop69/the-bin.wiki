Leverage touchscreen UX.  Overhead 2-D.  Orthogonal? Evolve per realm?  As memory and storage increase the player can see more of the map at one time.
## Areas
* A realm may be divided into discrete areas or they may "flow" together
* If discrete:
 * The character may move freely in a rectangular area smaller than the screen and centered on the screen
 * Detect when character movement will take character out of this area and scroll background rather than move character
* When the edge of the area is equal to the edge of the screen, then let the character move to the edge.
* When the character reaches the edge itself, load the next area.
## Tiles
* Each area is divided into a grid of equally sized tiles.
* Each tile may have a background, or the background of the area may suffice
* Features on the area will be defined in units of tiles with the feature anchored on a corner tile
* Each feature will have "sides"
* The number of sides on a feature will correspond to the total length of the outer edge of the feature expressed in tile units
* Each side will have properties:
 * Stops character movement (conditionally - i.e.: use item or action)
 * Entrance to a structure
 * Entrance to another realm/map/underground
* Each feature may have state associated with it
 * Visited
 * Open
 * Closed
* Each side may have state associated with it
 * Visited
 * Open
 * Closed