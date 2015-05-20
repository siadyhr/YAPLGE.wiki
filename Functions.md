List of functions

# Drawing functions

## `YAPLGE.drawTable(map, image, quads, tileSize, x, y)`

###Input:
* `map`: a nested table made of numbers. The integers inside relate to `quads`, so if `map[1][1]=2`, the image in `image` on `quads[2]` will be drawn.
* `image`: An image file
* `quads`: A table of quads
* `tileSize`: A number specifying the width *and* height of the tiles. Used to determine how far the tiles shall be drawn from each other, so by specifying a larger size than actual, the tiles will have space between them (and a lot of stuff will probably begin to break)
* `x`: The x-coordinate for the top-left most tile
* `y`: The y-coordinate for the top-left most tile

### Draws
Specified things on the screen :)

# Import style functions

## `importTileMap(file,tileSize)`

###Input: 
* an image file. `Image size/tileSize` should be an integer for best results
* the size of the tiles in pixels. This is for both width and height, ie. square quads

###Returns: A table of quads.
Quads will be counted from 1, which is top-left corner, then going right, then lines downwards (like reading a LTR language).