Sample Map File: [Destination](https://github.com/davechurchill/stardraft/blob/master/bin/maps/(2)Destination.scx.txt)

The map files are specified in an ASCII text file with the following format:

The first line of the file is `width height` specifying the build-tile width and height of the map

The second line is `n x1 y1 x2 y2 ... xn yn` specifying the `n` start locations of the map

The next `height` lines of the file specify each build tile row of the map in ASCII - syntax:
* `U` - unwalkable tile
* `W` - walkable tile, but not buildable
* `B` - buildable tile, implies walkable
* `D` - cannot build depot here, too close to resources, implies walkable
* `M` - mineral tile (2 tiles per mineral)
* `G` - gas tile (8 tiles per geyser)
* `N` - neutral doodad

The next `4*height` lines specify each walk-tile row of the map in ASCII, with the following syntax:
* `0` - tile is walkable
* `1` - tile is not walkable

# StarCraft Grid Granularity
- Position = 1x1 Pixel = Determines unit positioning / bounding boxes
- WalkTile = 4x4 Pixel = Determines walkability map
- BuildTile = 32x32 Pixel = Determines buildability map

Build tiles are composed of `4x4` walk tiles, and if any walk tile within a build tile is not walkable, then the build tile is considered not walkable in the map syntax above