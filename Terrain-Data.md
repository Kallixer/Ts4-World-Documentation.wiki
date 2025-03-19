> **Type:** 0x9063660D

*Basic terrain data*

Related; [[DST Image]], [Chunks](https://github.com/Kallixer/Ts4-World-Documentation/wiki/Terminology#chunks), [[World Landing Strip]]

| Table of Contents |            |            |            |       |      |
| :---------------: | :-------:  | :--------: | :-------:  |:---:  |:---: |
| [Data](https://github.com/Kallixer/Ts4-World-Documentation/wiki/Terrain-Data#data) | [Function of Values](https://github.com/Kallixer/Ts4-World-Documentation/wiki/Terrain-Data#function-of-values) | [Chunk Data](https://github.com/Kallixer/Ts4-World-Documentation/wiki/Terrain-Data#chunk-data) | [Color Map Data](https://github.com/Kallixer/Ts4-World-Documentation/wiki/Terrain-Data#color-map-data) | [Color Map Properties Data](https://github.com/Kallixer/Ts4-World-Documentation/wiki/Terrain-Data#color-map-properties-data) | [Terrain Sound Types](https://github.com/Kallixer/Ts4-World-Documentation/wiki/Terrain-Data#terrain-layer-sound-types) |

---
## **Data:**
	ChunkData: [List]
		Entry:
			BlendData: [List]
			Depth:
			LotInfoData: [List]
			Width:
			X:
			Z:
	ColorMapData: [List] (Terrain textures)
		Entry:
			Key: (ResourceKey for DST Image)
			Path: File path of image
	ColorMapPropertiesData: [List] (Properties for the terrain textures)
		Entry:
			Key: (ResourceKey for DST Image)
			Key2: (ResourceKey for DST Image)
			Key3:
			Key4:
			Key5:
			LayerName:
			Path: File path of image
			SoundType: (What sound footsteps should make on specific terrain)
			SpecularScale:
			TerrainType:
	GridScale:
	GroupID:
	HeightScale:
	HeightToleranceFraction:
	HighLODMaxChunkVertices:
	HighLODMaxVertices:
	LowLODMaxChunkVertices:
	MapHeight:
	MapWidth:
	SpecularCubeTexture: (ResourceKey)
	SpecularCubeTexturePath: File path
	U1:
	Version: Resource Version


---
## Function of Values

* MapHeight and MapWidth is needed if you want to maximize the space Sims can walk on and use. Great information for World Landing Strip.

|          Type           |                Description                 | Example (Hexadecimal) | Example (Converted) |
| :---------------------: | :----------------------------------------: | :-------------------: | :-----------------: |
|       HeightScale       |               Scale of Height              |        0000012C       |         300         |
| HighLODMaxChunkVertices | Max number of Vertices per High LOD Chunk  |        00001770       |         6000        |
|    HighLODMaxVertices   |     Max number of Vertices per High LOD    |        00019E10       |         106000      |
| LowLODMaxChunkVertices  |  Max number of Vertices per Low LOD Chunk  |        00000708       |         1800        |
|    LowLODMaxVertices    |    Max number of Vertices per Low LOD      |        00000708       |         35600       |
|        MapHeight        |               Size of the Map              |        00000180       |          384        |
|         MapWidth        |               Size of the Map              |        00000180       |          384        |

---
## Chunk Data

* Contains Information about the size and location of a terrain chunk
* The number of entries correspond to the number of chunks

|  Type |      Description       | Example (Hexadecimal) | Example (Converted) |
| :---: | :--------------------: | :-------------------: | :-----------------: |
| Width | The width of the chunk |        00000080       |         128         |
|   X   | Location on the X Axis |        00000100       |         256         |
|   Z   | Location on the Z Axis |        00000080       |         128         |

---
## Color Map Data

* Contains Information about textures for the terrain

---
## Color Map Properties Data

* Contains Information about textures for the terrain
* Contains Terrain Texture Layers
* Contains Sound Type of the Layer Sims walk on (example: when Sims walk on Sand, we will hear the corresponding Sound Type)
* 

### Terrain Layer Sound Types

|     Type     |      Pack Example       |         World Example       | 
| :----------: | :---------------------: | :-------------------------: |
|   Default    |   Businesses & Hobbies  |     EP18_NewTown_01.world   |
|     Dirt     |   Businesses & Hobbies  |    EP18_NewTown_01.world    |
|     Snow     |       Snowy Escape      |   EP10_BaseCamp_01.world    |
|    deepsnow  |       Snowy Escape      |   EP10_BaseCamp_01.world    |
|    Stone     |        Get to Work      |  EP01_AlienWorld_01.world   |
|   Leaves     |        Get to Work      |  EP01_AlienWorld_01.world   |
|     Puddle   |        Get to Work      |  EP01_AlienWorld_01.world   |
|     Grass    |        Get to Work      |  EP01_CivicCenter_01.world  |
|     Sand     |    My Wedding Stories   |    GP11_Coastal_01.world    |
|    Gravel    |       Cats & Dogs       |     EP04_Harbor_01.world    |
|    Cement    |         Get Famous      | EP06_EastHollywood_01.world |
|    Brick     |         Get Famous      |    EP06_Studio_01.world     |
| Pine Needles |        Snowy Escape     | EP10_MountainTown_01.world  |