> **Type:** 0xAE39399F

*Each file is a chunk of the visual terrain in the world with a texture.*
- Should not be confused with Terrain KD Tree which is a *invisible* "representation" of the Terrain Mesh which Sims route on and the Camera rests on.
- As this a 3D model, its data is not meant to be edited directly (in S4S), but rather a 3D editor

---
### Data
	Bounds:
		MaxX:
		MaxY:
		MaxZ:
		MinX:
		MinY:
		MinZ:
	Indices: [List]
	LayerIndexCount:
	Passes: [List]
		Entry:
			Bounds:
				MaxX:
				MaxY:
				MaxZ:
				MinX:
				MinY:
				MinZ:
			IsLigting:
			IsOpaque:
			Layers: [List]
			Triangles: [List]
	RenderableMeshes: [List]
	Version: Resource Version
	Vertices: [List]
		Entry:
			MorphY:
			X:
			Y:
			Z:
