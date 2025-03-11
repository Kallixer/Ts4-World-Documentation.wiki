> **Type:** 0x810A102D

*Lot placements/rotations, Off lot non-usable object data, placement/rotation (trees, streetlights etc).*

---
### Data
	ObjectsManagers: [List]
		ObjectManagerLotData: (Lot Parameters)
			Data: [List]
				ID:
					ObjectManagerID: (Not an instance)
					Tag: ID
				ObjectManagerLotData:
					LotData: [List]
						SizeX:
							Tag: SIZX
							TileCountX:
						SizeZ:
							Tag: SIZZ
							TileCountZ:
						Position:
							Position: Lot coordinates
							Tag: POS
						Rotation:
							Rotation: Lot rotation
							Tag: ROT
					Tag: LOT
		ObjectManagerObjectData: (Object Parameters)
			Data: [List]
				ID:
					ObjectManagerID:
					Tag: ID
				Entry:
					ObjectData: [List]
						ID:
                            ObjectID: Object ID
                            Tag: ID
                        Position:
                        Rotation:
                        Scale:
                        MinSpecLOD:
                        ParentID:
                        Slot:
                        CanHaveSnow: (Boolean)
                        OPRP:
					Tag: OBJ
