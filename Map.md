## Map
This class can be used to create and manage a tile-based map, using UV-mapped PShapes.

### Constructor

The constructor of the Map class takes four parameters:

- `chunkTilesAcross`: the number of tiles in each chunk (a chunk is a PShape that contains a group of tiles).
- `chunksX`, `chunksY`: the number of chunks along the x-axis and the y-axis of the map.

- `tileSizePixels`: the size of each tile in pixels.

The constructor creates an array of bytes to store the tile types for each tile in the map. It also creates an array of PShapes to store the chunks that will be rendered on the screen. Each chunk is initialized with a default tile chunk PShape.

### setTexture
This method takes a PImage and two integers as parameters. It sets the texture image that will be used to draw the tiles, the number of tiles along the x-axis of the texture, and the resolution of each tile in the texture. It then updates the texture of each chunk in the chunks array.
### updateChunk
This method takes two integers as parameters: the X and Y indexes of a chunk. It updates the UV coordinates of each tile in the chunk specified, based on the tile type specified in the map array. It uses the `setTextureUV` method of the PShape class to set the UV coordinates of each vertex of each tile.
### render
This method takes two integers as parameters: the X and Y components of the player's position. It renders the chunks around the player's position on the screen. It calculates the chunk coordinates of the player, and the offset of the chunks relative to the center of the screen. It then loops through the chunks array and draws each chunk that is within the screen bounds using the `shape` method of the Processing Java API.
### createTileChunk
This is a private method that should not be used. It takes three integer as parameters. It creates a tile chunk PShape with a given number of tiles along the x-axis and y-axis, and a given tile size in pixels. It uses the `createShape` method of the Processing Java API to create a group PShape, and adds a rectangle PShape for each tile in the group.
