> **Type:** 0x810A102D

*Lot placements/rotations, Off lot non-usable object data, placement/rotation (trees, streetlights etc).*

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

---
### Lot Data

Contains the ObjectManagerID which is the LotID

---


### Lot Size

Numbers are in Hexadecimal Format. The standard biggest EA Lot is 64*64, however the game can handle bigger Lots.

Standard EA Lot Sizes in Hexadecimal (_Not all lot sizes are mentioned, you can have any._)

| Size | Hexadecimal Size | 
| :--: | :--------------: |
|  64  |     00000040     |
|  50  |     00000032     |
|  40  |     00000028     |
|  30  |     0000001E     |
|  20  |     00000014     |
|  18  |     00000012     |
|  17  |     00000011     |
|  16  |     00000010     |
|  15  |     0000000F     |
|  10  |     0000000A     |


---
### Lot Rotation

- The game uses Euler Rotation on the Z-axis in Radians.

- How to calculate the Radians? Degrees x π / 180

* _For example: 185° x π / 180 = 3.228859 radians_

### Common Lot Rotation Values

|           Degrees          |  Radians | 
| :------------------------: | :------: |
|         0° (default)       | 0.000000 |
|     90° (quarter turn)     | 1.570796 |
|     180° (half turn)       | 3.141593 |
| 270° (three-quarter turn)  | 4.712388 |