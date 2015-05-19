Leverage touchscreen UX.  Overhead 2-D.  Orthogonal? Evolve per realm?  As memory and storage increase the player can see more of the map at one time.
# Navigation
## Overworld
The overworld may look like a printed circuit board, except the traces will be only one-bit wide.  Each "village" will be a tangle of traces (because there are more places to visit).
### Transistors
* There will be "transistors" along the way as the bit travels the overworld.
* Transistors will flicker at a clock rate. The closer the match to the bit's clock, the easier it is to travel through them.
* Some will be impossible to cross, but in fact are oscillating so quickly that the bit can't perceive their rate.
* These will seem to slow down as the bit's clock speed increases.
* The bit may take it's chances jumping into quickly (but perceptibly) oscillating transistor, but if they miss, a monster may/will appear.
### Demultiplexer
* Switch that allows the bit to go in one of two directions
* Could be more than two if the bit perhaps applies a mask to it?
## Village
* It would be tiresome to have to switch demuxes to navigate.  Ideas?
## Dungeons
* Same as villages, but with puzzles, maybe?
## Areas - Original Text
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