> **Type:** 0x18F3C673

*World Light placements/data.*

### Data
	Items:
		Entry:
			DefinitonInstance:
			F10: Green Color
			F11: Blue Color
			F12: Opacity
			F13:
			F14: Size
			F8:
			F9: Red Color
			Flags: Edge Appearance 
			ObjectID: FNV64 Hash
			Orientation: Quaternion Rotation
			Position: X, Z, Y
			S1:
			U1:
			U4:
			U5:

---
### Types of Light Definitions 

|                 Type                |     Hash IDs       |
| :---------------------------------: | :----------------: |
|            gizmoSpotLight           |  0000000000000D24  |
|           gizmoPointLight           |  0000000000000D23  |

---
### Function of Values 

|     Type    |          Function          |                   Explanation                   |
| :---------: | :------------------------: | :---------------------------------------------: |
|     F10     |         Green Channel      |                Normalized RGB Value             |
|     F11     |         Blue Channel       |                Normalized RGB Value             |
|     F12     |    Opacity (Between 0-1)   |      The lower the value, the less opacity      |
|     F13     |   Intensity, Brightness    | Usually set between 1-5. Setting it higher makes it very bright |
|     F14     |             Size           |                                                 |
|      F8     |                            |                                                 |
|      F9     |        Red Channel         |                Normalized RGB Value             |
|    Flags    |            Edges           |         Hard: 0000000F - Soft: 00000007         |
|   ObjectID  |         FNV64 Hash         |                 Unique Instance                 |
| Orientation |     Quaternion Rotation    |                Rotation of Light                |
|   Position  | Placement of Light (X,Z,Y) | Setting Z value higher or lower influences size |
---
### Color Channels - F9, F10, F11

| Parameter | Color Channel |       Normalized Range (0–1)       | RGB Range (0–255) | 
| :-------: | :-----------: | :--------------------------------: | :---------------: |
|     F9    |      Red      |   0.0 (no red) to 1.0 (full red)   |       0–255       |
|    F10    |     Green     | 0.0 (no green) to 1.0 (full green) |       0–255       |
|    F11    |      Blue     |  0.0 (no blue) to 1.0 (full blue)  |       0–255       |

To convert standard RGB color values (ranging from 0 to 255) into Sims 4’s normalized RGB format (0 to 1) use this format: Normalized RGB = RGB (0–255)/255
 
Example Conversion for the color #b64141:

| Standard RGB (0–255) |    Calculation     | Normalized RGB (F9, F10, F11) |
| :------------------: | :----------------: | :---------------------------: |
|        Red: 182      | 182 ÷ 255 ≈ 0.7137 |           F9: 0.7137          |
|       Green: 65      | 65 ÷ 255 ≈ 0.2549  |          F10: 0.2549          |
|       Blue: 65       | 65 ÷ 255 ≈ 0.2549  |          F11: 0.2549          |



