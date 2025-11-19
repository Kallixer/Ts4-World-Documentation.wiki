> **Type:** 0xAE39399F

*Each file is a chunk of the visual terrain in the world with a texture. The file itself does not contain the texture, and is divided with the use of a restricted quad tree.*
- Should not be confused with Terrain KD Tree which is a *invisible* "representation" of the Terrain Mesh which Sims route on and the Camera rests on.
- As this a 3D model, its data is not meant to be edited directly (in S4S), but rather a 3D editor


***


### Scaling
The coordinates are scaled up when stored in the file, and therefore needs to be scaled when decoded or loaded into a 3D Software. 
<br>The correct scaling can easily be found in the accompanying Terrain KD-Tree.

|                Pack                |                      Scaling                     |
| :--------------------------------: | :----------------------------------------------: |
|  BG, EP01, EP02, EP03, EP18, GP01, GP02  |  0.015625, 0.0045777066, 0.015625 (X, Y, Z)      |
|  EP04/GP6 >                        |  0.00390625, 0.0045777066, 0.00390625 (X, Y, Z)  |


***
### LOD

Each Terrain Mesh has a High and Low LOD. 

Low LOD: AE39399F!00000000!0001 - example: 0001000001800200
<br>Normal: AE39399F!00000000!0000 - example: 0000000001800200

