> **Type:** 0x4F726BBE

*Maps out how the world can be traversed, and what different areas are considered with flags*

- Related; [[World Object Data]]

---
### Data
	LinkVersion:
	MaxHeight:
	MaxHeightOverride: [List]
	MinHeight:
	MinHeightOverride: [List]
	ObjectPolygons: [List]
	RoutingPolygons: [List] Maps out what areas are accessable/inaccessable
		Entry:
			Bounds:
				Max:
				Min:
			Flags:
				Discouraged:
				Enabled:
				Encouraged:
				LandingStrip:
				NoRaycast:
				Pathing:
				Placement:
				PlacementsSlotted:
				TerrainCutout:
				Value:
			IntersectionFlags:
				Columns:
				Fences:
				FenestrationNode:
				Foundations:
				ModularStairs:
				Objects:
				ObjectsOfSameType:
				ReservedSpace:
				Roofs:
				Sims:
				Trim:
				Value:
				Walls:
			IntersectionType:
				Columns:
				Fences:
				FenestrationNode:
				Foundations:
				ModularStairs:
				Objects:
				ObjectsOfSameType:
				ReservedSpace:
				Roofs:
				Sims:
				Trim:
				Value:
				Walls:
			LevelOffset:
			NameHash:
			PointList: [List] Each coordinate marks a corner of the mapped out area
				Entry:
					X: Coordinate
					Y: Coordinate
			Priority:
			SurfaceAttributeFlags:
			SurfaceTypeFlags:
				Air:
				AnySurface:
				FencePost:
				Floor:
				Pond:
				Pool:
				Roof:
				Terrain:
				Value:
			
	TemplateKey: (ResourceKey)
	Version: Resource Version
