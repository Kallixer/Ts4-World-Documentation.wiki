> **Type:** 0x810A102D

*Lot placements/rotations, Off lot non-usable object data, placement/rotation (trees, streetlights etc).*

| Table of Contents |            |            |            |       |      |
| :---------------: | :-------:  | :--------: | :-------:  |:---:  |:---: |
| [Data](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Lights-Info#data) | [Function of Values](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Lights-Info#function-of-values) | [Light Definitions](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Lights-Info#types-of-light-definitions) | [Color Channels](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Lights-Info#color-channels---f9-f10-f11) | [Conversion Example](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Lights-Info#example-conversion-for-the-color-b64141) | [EA Color Examples](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Lights-Info#example-colors-by-ea-from-ep16_downtown_01world) |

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
						ObjectID: Object ID
						Tag: ID
						Position: X, Z, Y
						Rotation: Quaternion (X, Y, Z, W)
						Scale:
						MinSpecLOD: 255
						ParentID:
						Slot:
						CanHaveSnow: (Boolean)
						OPRP:
					Tag: OBJ	

## ObjectManagerLotData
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
---
## ObjectManagerObjectData

Contains non-playable objects such as Houses, Plants etc.

### Function of Values 

|     Type    |           Function           |                   Explanation                   |
| :---------: | :--------------------------: | :---------------------------------------------: |
|      ID     |          FNV64 Hash          |                  Unique Instance                |
|   Position  |            X, Z, Y           |                       Location                  |
|   Rotation  |   Quaternion (X, Y, Z, W)    |     Controls the rotation in all directions     |
| Definition  |Definition Name and FNV64 Hash| Tag: DGUD; Only need to add the Hash ID of the object |
|   Scale     |              Size            |   1 is normal size; below 1: smaller; above: 1 bigger    |
|  MinSpeclod |                              |  Tag: MLOD; MinSpecLOD: 255                   |
|  ParentID   |      Parent Object ID        | Tag: PTID; Example: Chairs have parentID of a Table |
|    Slot     |           Slot Hash          | Example: Chairs need the Sloth Hash of the Parent Object: Table |
| CanHaveSnow |            0 or 1            | 0 = can't have snow; 1 = can have snow |