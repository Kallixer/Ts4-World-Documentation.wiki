![world file](https://github.com/user-attachments/assets/aa2a140b-292f-4a0f-8648-1b23b13f3e64)

## Instances & IDs

- **World Lot Architecture/Objects Instance** is hash of the last part in the Lot Template ID with 1- added before. So the Lot Template ID 000000008FB03C70 would be 1-8FB03C70, which would hash into 0D90EF535AD04590.
- **Career Lot ID** is decimal conversion of the Lot Description instance as hex
- **World Water Chunk Instance (BG)** is a 64bit hash of .world file name + chunk number. _Example; GD_wardVenue_01_0 = GD_wardVenue_01 Chunk#0, which hashes to e389c747890277a1_