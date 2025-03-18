> **Type:** 0x810A102D

*Lot placements/rotations, Off lot non-usable object data, placement/rotation (trees, streetlights etc).*

| Table of Contents |            |            |            |       |
| :---------------: | :-------:  | :--------: | :-------:  |:---:  |
| [Data](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Data#data) | [Lot Data](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Data#lot-data) | [Lot Size](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Data#lot-size) | [Lot Rotation](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Data#lot-rotation) | [ObjectManagerObjectData](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Data#objectmanagerobjectdata) |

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

* Numbers are in Hexadecimal Format. The standard biggest EA Lot is 64*64, however the game can handle bigger Lots.
* Making lots smaller will result in holes in the world as the terrain around has a cutout for the lot.
* Making lots intersect will cause issues with clicking on the ground (where they intersect you will always get the option to travel to the other lot)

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

|     Type    |           Function           |                   Explanation                   | Standard Tag |
| :---------: | :--------------------------: | :---------------------------------------------: | :---------: |
|      ID     |          FNV64 Hash          |                  Unique Instance                | ID |
|   Position  |            X, Z, Y           |                       Location                  | POS |
|   Rotation  |   Quaternion (X, Y, Z, W)    |     Controls the rotation in all directions     | ROT |
| Definition  |Definition Name and FNV64 Hash| Only need to add the Hash ID of the object | DGUD |
|   Scale     |              Size            |   1 is normal size; below 1: smaller; above: 1 bigger    | SCAL |
|  MinSpeclod |                              |  MinSpecLOD: 255                   | MLOD |
|  ParentID   |      Parent Object ID        | Example: Chairs have parentID of a Table | PTID |
|    Slot     |           Slot Hash          | Example: Chairs need the Sloth Hash of the Parent Object: Table | SLOT |
| CanHaveSnow |            0 or 1            | 0 = can't have snow; 1 = can have snow | SNOW |