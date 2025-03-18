> **Type:** 0x18F3C673

*World Light placements/data.*

| Table of Contents |            |            |            |       |      |
| :---------------: | :-------:  | :--------: | :-------:  |:---:  |:---: |
| [Data](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Lights-Info#data) | [Function of Values](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Lights-Info#function-of-values) | [Light Definitions](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Lights-Info#types-of-light-definitions) | [Color Channels](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Lights-Info#color-channels---f9-f10-f11) | [Conversion Example](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Lights-Info#example-conversion-for-the-color-b64141) | [EA Color Examples](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Lights-Info#example-colors-by-ea-from-ep16_downtown_01world) |

### Data
	Items:
		Entry:
			DefinitonInstance:
			F10: Green Channel
			F11: Blue Channel
			F12: Opacity
			F13: Intensity
			F14: Size
			F8:
			F9: Red Channel
			Flags: Edge Appearance 
			ObjectID: FNV64 Hash
			Orientation: Quaternion Rotation
			Position: X, Z, Y
			S1:
			U1:
			U4:
			U5:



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
### Types of Light Definitions 

|                 Type                |     Hash IDs       |
| :---------------------------------: | :----------------: |
|            gizmoSpotLight           |  0000000000000D24  |
|           gizmoPointLight           |  0000000000000D23  |
---
### Color Channels - F9, F10, F11

| Parameter | Color Channel |       Normalized Range (0–1)       | RGB Range (0–255) | 
| :-------: | :-----------: | :--------------------------------: | :---------------: |
|     F9    |      Red      |   0.0 (no red) to 1.0 (full red)   |       0–255       |
|    F10    |     Green     | 0.0 (no green) to 1.0 (full green) |       0–255       |
|    F11    |      Blue     |  0.0 (no blue) to 1.0 (full blue)  |       0–255       |

To convert standard RGB color values (ranging from 0 to 255) into Sims 4’s normalized RGB format (0 to 1) use this format: Normalized RGB = RGB (0–255)/255
 
### Example Conversion for the color #b64141:

| Standard RGB (0–255) |    Calculation     | Normalized RGB (F9, F10, F11) |
| :------------------: | :----------------: | :---------------------------: |
|        Red: 182      | 182 ÷ 255 ≈ 0.7137 |           F9: 0.7137          |
|       Green: 65      | 65 ÷ 255 ≈ 0.2549  |          F10: 0.2549          |
|       Blue: 65       | 65 ÷ 255 ≈ 0.2549  |          F11: 0.2549          |

---
### Example Colors by EA (from EP16_Downtown_01.world)

| Color Hex |    F9      |     F10    |    F11     | Color |
| :-------: | :-------:  | :--------: | :-------:  |:---:  |
|  #BCB660  | 0.7372549  | 0.7137255  | 0.3764706  |![BCB660](https://github.com/user-attachments/assets/b65cd5ff-0f6d-41dd-abb1-1dace9883b71)|
|  #E9830F  | 0.9137255  | 0.5137255  | 0.05882353 |![E9830F](https://github.com/user-attachments/assets/ae98ec9d-9320-4781-8061-8f019d3bac99)|
|  #85DDD3  | 0.52156866 | 0.8666667  |  0.827451  |![85DDD3](https://github.com/user-attachments/assets/120bbab6-7fcd-428b-a394-b7087fb0416b)|
|  #FFFFFF  |      1     |      1     |      1     |![FFFFFF](https://github.com/user-attachments/assets/ceb883ef-a65f-43f8-8346-256fd490b0e1)|
|  #D9E56B  | 0.8509804  | 0.8980392  | 0.41960785 |![D9E56B](https://github.com/user-attachments/assets/7bece391-26fb-424a-9a8d-9c23b4459319)|
|  #88B332  | 0.53333336 | 0.7019608  | 0.19607843 |![88B332](https://github.com/user-attachments/assets/4b66e5bc-2349-4a9f-8409-8019a2fd98ba)|
|  #D3CA53  |  0.827451  | 0.7921569  | 0.3254902  |![D3CA53](https://github.com/user-attachments/assets/48d4205c-b549-48fd-b493-8ba47d7e2779)|
|  #71E899  | 0.44313726 | 0.9098039  |     0.6    |![71E899](https://github.com/user-attachments/assets/25cc55bd-3423-4b4f-a5ce-94a779eb9872)|
|  #16F05E  | 0.08627451 | 0.9411765  | 0.36862746 |![16F05E](https://github.com/user-attachments/assets/f191ed6c-d237-4a07-b2d5-530cb3b3f21c)|
|  #B3324E  | 0.7019608  | 0.19607843 | 0.30588236 |![B3324E](https://github.com/user-attachments/assets/a3854a54-80c9-4d79-863d-a506c0fc81c1)|
|  #D5264C  | 0.8352941  | 0.14901961 | 0.29803923 |![D5264C](https://github.com/user-attachments/assets/0e6a4a37-e64a-4696-a027-ce8ade609243)|
|  #EDBD8F  | 0.92941177 | 0.89411765 | 0.56078434 |![EDBD8F](https://github.com/user-attachments/assets/05d2fa07-1ca5-4d8c-916e-1035d30bfc7c)|
|  #DBCD62  | 0.85882354 | 0.8039216  | 0.38431373 |![DBCD62](https://github.com/user-attachments/assets/cca98132-0e1b-4ada-a03d-4a306658bb60)|
|  #AA64D6  | 0.6666667  | 0.39215687 | 0.8392157  |![AA64D6](https://github.com/user-attachments/assets/6d3c8037-b17e-4814-8e50-dc958778d9c3)|
|  #94EBB1  | 0.5803922  | 0.92156863 | 0.69411767 |![94EBB1](https://github.com/user-attachments/assets/4901e1a3-f3f2-4481-9b88-67a2321f2e32)|
|  #5DD884  | 0.3647059  | 0.84705883 | 0.5176471  |![5DD884](https://github.com/user-attachments/assets/e00410b8-7158-4655-a091-1bbdabf1103f)|
|  #E1BB95  | 0.88235295 | 0.73333335 | 0.58431375 |![E1BB95](https://github.com/user-attachments/assets/526dd366-e40f-4278-afa1-5387e67a6a92)|
|  #DADA0E  | 0.85490197 | 0.85490197 | 0.05490196 |![DADA0E](https://github.com/user-attachments/assets/bdddccbf-8b15-4f66-903c-7a3c91e6ba57)|



