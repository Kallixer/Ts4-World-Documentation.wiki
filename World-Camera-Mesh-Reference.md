> **Type:** 0x033B2B66

Related; [[Terrain KD-Tree]]

- Responsible for extra camera heights. With correct Mesh Reference and KD-Tree, it's possible to add custom heights to the camera for certain chunks (for example for high-rise buildings in a city). Not needed for a world to function as by default camera follows the Terrain and Road Chunk's heights.

### Data
	Models: [List]
		Entry:
			Group:
			Instance: (FNV64 Hexadecimal)
			Type: (01661233)
	Points: [List]
		Entry:
			Vector2: (Chunk Coordinate)
	TerrainKDTreeList: [List]
		Entry:
			Group:
			Instance: (FNV64 Hexadecimal)
			Type: (033B2B66)
	TerrainKDTreeReference:
		Group:
		Instance: (FNV64 Hexadecimal)
		Type: (033B2B66)
	U1:
	U2:
	U3:
	Version: Resource Version