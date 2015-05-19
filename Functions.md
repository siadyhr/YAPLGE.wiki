List of functions

# Import style functions

## `importTileMap(file,tileSize)`

###Input: 
* an image file. `Image size/tileSize` should be an integer for best results
* the size of the tiles in pixels. This is for both width and height, ie. square quads

###Returns: A table of quads.
Quads will be counted from 1, which is top-left corner, then going right, then lines downwards (like reading a LTR language).