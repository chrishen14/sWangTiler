## Description

sWangTiler is a java implementation that generates wang tiles from any given input image.
By assembling wang tiles that share common edges (like domino pieces) one may generate textures of any desired size.

Wang tiles greatly reduce visible repetitions making textures seem more natural and thus improve the quality of any graphic application like games, simulations etc.

This implementation is based on the strict wang tile algorithm as proposed by Xinyu Zhang and Young J. Kim in "Efficient Texture Synthesis Using Strict Wang Tiles". In order to calculate the lowest cost path between any edge- and sample image an implementation of Dijkstra's algorithm is used which was found in the java graph library 'JGraphT'.

Credits to all mentioned parties.
 
## Features
- Generate a group of 4, 8 or 16 Wang tiles
- Supports Wang tiles in multiple resolutions:16x16, 32x32, 64x64, 128x128
- Colors to indicate common edges
- Create large preview texture from tiles
- Save tiles individualy or packed as one image

## Screenshots

Concept:
![Concept](docs/concept.png)

Example:
![Example](docs/example.png)

Interface:
![Interface](docs/interface.png)

Interface Full:
![Interface Full](docs/interfaceFull.png)

Samples:
![Samples](docs/samples.png)