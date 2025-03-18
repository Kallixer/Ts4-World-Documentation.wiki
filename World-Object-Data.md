> Type: 0xFCB1A1E4

> Contains: LotID

*Data for different spawnpoints, OceanEntryPoints, Stairs, in world etc. Also a list of all lots and objects in the world linking them to a World Landing Strip*

Related: [[Footprint]], [[World Landing Strip]] 

| Table of Contents |            |            |            |            |            |
| :---------------: | :-------:  | :--------: | :-------:  | :-------:  | :-------:  |
| [Data](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Object-Data#data) | [Locators for Lot:*****](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Object-Data#types-of-locators-for-lot) | [Objects for Lot:*****](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Object-Data#function-of-values-for-objects-in-lot) | [ObjectsNoScript for Lot:*****](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Object-Data#function-of-values-for-objectsnoscript-in-lot) | [Objects2 for Lot:0](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Object-Data#types-of-objects2-for-lot0) | [Locators for Lot:0](https://github.com/Kallixer/Ts4-World-Documentation/wiki/World-Object-Data#types-of-locators-for-lot0) | 


---


## Data
	Lots: [List]
		Lot:0: (Always present)
			FootprintKey: (ResourceKey, always empty in Lot:0)
			Locators: [List] (World spawn points, see list below)
				Entry:
					DefinitionInstance:
					FootprintKey: (ResourceKey for Footprint)
					Orientation:
					Position:
					Scale:
			LotID: 00000000 (Always for Lot:0)
			Objects: [List]
			Objects2: [List] (Holds parameters for off-lot stairs)
				Entry:
					Locators:
						DefinitionInstance:
						FootprintKey: (ResourceKey for Footprint)
						Orientation:
						Position:
						Scale:
					U1:
			ObjectsNoScript: [List]
			U1:
		Entry: (Actual Lot)
			FootprintKey: (ResourceKey for World Landing Strip)
			Locators: [List] (Lot spawn points)
				Entry:
					DefinitionInstance:
					FootprintKey: (ResourceKey for Footprint)
					Orientation:
					Position:
					Scale:
			LotID: ID for specific lot
			Objects: [List] (Playable/Interactable Objects)
				Entry:
					AccumulatesSnow:
					DefinitionInstance:
					FootprintKey: (ResourceKey for Footprint)
					Orientation:
					Position:
					Scale:
					MinSpecLod: 255
					ObjectID:
					ParentID:
					SlotHash:
					U1:
			Objects2: [List]
			ObjectsNoScript: [List] (Non-Playable/Non-Interactable Objects)
				Entry:
					AccumulatesSnow:
					DefinitionInstance:
					FootprintKey: (ResourceKey for Footprint)
					Orientation:
					Position:
					Scale:
					MinSpecLod: 255
					ObjectID:
					ParentID:
					SlotHash:
					U1:
			U1:
	Version: Resource Version

---

## Lot:\*\*\*\*\*\*

### Types of Locators for Lot:\*\*\*\*\*\*

|                 Type                |           Description            |     Hash IDs       |    FootprintKey    |
| :---------------------------------: | :------------------------------: | :----------------: | :----------------: |
|       Spawner_VisitorArrival        |      Spawnpoint for Arrival      |  00000000000062B5  |  D1E4927DCBFD4DBA  |
|           Spawner_Arrival           |   Spawnpoint for Player Arrival  |  00000000000062B2  |  68AD31F2CEF11600  |


### Function of Values for Objects in Lot:\*\*\*\*\*\*
* Objects Sims can interact with in the world, for example: Market stalls, chairs etc.

|        Type        |           Function           |                   Explanation                   |
| :----------------: | :--------------------------: | :---------------------------------------------: |
|  AccumulatesSnow   |            0 or 1            |      0 = can't have snow; 1 = can have snow     |
| DefinitionInstance |Definition Name and FNV64 Hash|    Only need to add the Hash ID of the object   |
|    FootprintKey    |Object's Footprint Instance ID|  Good for restricting Pathing (Sims won't walk through object) |
|     Orinetation    |   Quaternion (X, Y, Z, W)    |     Controls the rotation in all directions     |
|      Position      |            X, Z, Y           |                       Location                  |
|       Scale        |              Size            |   1 is normal size; below 1: smaller; above: 1 bigger    |
|    MinSpeclod      |                              |   MinSpecLOD: 255                   |
|       ObjectID     |          FNV64 Hash          |                  Unique Instance                |
|      ParentID      |      Parent Object ID        | Example: Chairs have parentID of a Table |
|       Slot         |           Slot Hash          | Example: Chairs need the Sloth Hash of the Parent Object: Table |


### Function of Values for ObjectsNoScript in Lot:\*\*\*\*\*\*
* Objects Sims can NOT interact with in the world, for example: plants, deco chairs etc.
* Contains the backdrop for clouds (usually called _Matte_...)

|        Type        |           Function           |                   Explanation                   |
| :----------------: | :--------------------------: | :---------------------------------------------: |
|  AccumulatesSnow   |            0 or 1            |      0 = can't have snow; 1 = can have snow     |
| DefinitionInstance |Definition Name and FNV64 Hash|    Only need to add the Hash ID of the object   |
|    FootprintKey    |Object's Footprint Instance ID|           Does not function            |
|     Orinetation    |   Quaternion (X, Y, Z, W)    |     Controls the rotation in all directions     |
|      Position      |            X, Z, Y           |                       Location                  |
|       Scale        |              Size            |   1 is normal size; below 1: smaller; above: 1 bigger    |
|    MinSpeclod      |                              |   MinSpecLOD: 255                   |
|       ObjectID     |          FNV64 Hash          |                  Unique Instance                |
|      ParentID      |      Parent Object ID        | Example: Chairs have parentID of a Table |
|       Slot         |           Slot Hash          | Example: Chairs need the Sloth Hash of the Parent Object: Table |

---

## Lot:0

### Types of Objects2 for Lot:0

|                 Type                |           Description            |     Hash IDs       |    FootprintKey    |
| :---------------------------------: | :------------------------------: | :----------------: | :----------------: |
|           WB_stairArch_01           |  Staircase Entry Point for Sims  |  0000000000038896  |  3F6D069932E62E79  |



### Types of Locators for Lot:0

|                 Type                |           Description            |     Hash IDs       |    FootprintKey    | Pack  |
| :---------------------------------: | :------------------------------: | :----------------: | :----------------: | :---: |
|           OceanEntryPoint           | Point where sim can enter ocean  |  0000000000032E57  |  0000000000032E57  |     BG    |
|       Spawner_VisitorArrival        |      Spawnpoint for Arrival      |  00000000000062B5  |  D1E4927DCBFD4DBA  |     BG       |
|           Spawner_Arrival           |   Spawnpoint for Player Arrival  |  00000000000062B2  |  68AD31F2CEF11600  |     BG      |
|           Spawner_Walkby            |      Spawnpoint for walkbys      |  00000000000062B3  |  B5D254556E6E5E05  |     BG       |
|         Spawner_RearWalkby          |                                  |  00000000000062B4  |  93C661BEB332679B  |     BG       |
| Spawner_Organizations_SecretSociety |                                  |  0000000000039C77  |  9CAA00C1130048D2  | EP08 |
|   Spawner_Walkby_SportsShellEP08    |                                  |  000000000003924B  |  B5D254556E6E5E05  | EP08  |
|   Spawner_Organizations_ArtsPark    |                                  |  0000000000039D1D  |  9CAA00C1130048D2  | EP08  |
|   Spawner_Organizations_ArtsQuad    |                                  |  0000000000039C6E  |  9CAA00C1130048D2  | EP08  |
|  Spawner_Organizations_ScienceQuad  |                                  |  0000000000039C75  |  9CAA00C1130048D2  | EP08 |
|    Spawner_CottageWorld_Foxhole     |                                  |  00000000000452E0  |  9CAA00C1130048D2  | EP11|
|  Spawner_CottageWorld_CritterTender |                                  |  00000000000452E1  |  9CAA00C1130048D2  | EP11 |
|            Spawner_Pier             |                                  |  000000000004FA0E  |  9CAA00C1130048D2  | EP12 |
|       spawner_Walkby_Shell_01       |                                  |  0000000000051080  |  9CAA00C1130048D2  | BG |
|      Spawner_EP18World_ShadyNPC     |                                  |  000000000006C356  |  9CAA00C1130048D2  | EP18  |
|         Spawner_MagicPortal         |                                  |  00000000000379EE  |  68AD31F2CEF11600  | GP08  |
|   Spawner_Batuu_Patrol_FirstOrder   |                                  |  000000000003D05E  |  9CAA00C1130048D2  | GP09 |
| Spawner_Batuu_FOOutpost_HoldingCell |                                  |  000000000003C880  |  9CAA00C1130048D2  | GP09  |
|      Spawner_Batuu_NPC_LTAgnon      |                                  |  000000000003C820  |  9CAA00C1130048D2  | GP09|
|  Spawner_Batuu_Patrol_Resistance_1  |                                  |  000000000003D05F  |  9CAA00C1130048D2  | GP09|
|  Spawner_Batuu_Patrol_Resistance_2  |                                  |  000000000003D060  |  9CAA00C1130048D2  | GP09|
|     Spawner_Batuu_NPC_ViMoradi      |                                  |  000000000003C81F  |  9CAA00C1130048D2  | GP09 |
|  Spawner_Arrival_HighResistanceRep  |                                  |  000000000003D18C  |  9CAA00C1130048D2  | GP09 |
|          Spawner_Starship           |                                  |  000000000003C6F4  |  9CAA00C1130048D2  | GP09 |
| Spawner_Batuu_MainStrip_FO_Entrance |                                  |  000000000003C881  |  9CAA00C1130048D2  | GP09|
|       Spawner_Batuu_Dwelling        |                                  |  000000000003C6C6  |  9CAA00C1130048D2  | GP09  |
|       Spawner_WolfTown_Greg         |                                  |  000000000004C532  |  9CAA00C1130048D2  | GP12  |
|     communityBoardObjectLocator     |                                  |  000000000005858C  |  6383E18C8E9ED3D6  | EP14 |
|         GenericWaypoint_00          | Waypoints for walking/bike paths |  0000000000064ABC  |  6383E18C8E9ED3D6  |     BG        |
|         GenericWaypoint_01          | Waypoints for walking/bike paths |  0000000000064AC1  |  6383E18C8E9ED3D6  |   BG       |
|         GenericWaypoint_02          | Waypoints for walking/bike paths |  0000000000064ABD  |  6383E18C8E9ED3D6  |    BG       |
|         GenericWaypoint_03          | Waypoints for walking/bike paths |  0000000000064ABE  |  6383E18C8E9ED3D6  |   BG        |
|         GenericWaypoint_04          | Waypoints for walking/bike paths |  0000000000064ABF  |  6383E18C8E9ED3D6  |     BG        |
|         GenericWaypoint_05          | Waypoints for walking/bike paths |  0000000000064AC0  |  6383E18C8E9ED3D6  |     BG      |
|         GenericWaypoint_06          | Waypoints for walking/bike paths |  0000000000064ACC  |  6383E18C8E9ED3D6  |    BG       |
|         GenericWaypoint_07          | Waypoints for walking/bike paths |  0000000000064ACD  |  6383E18C8E9ED3D6  |     BG       |
|         GenericWaypoint_08          | Waypoints for walking/bike paths |  0000000000064ACE  |  6383E18C8E9ED3D6  |    BG       |
|         GenericWaypoint_09          | Waypoints for walking/bike paths |  0000000000064ACF  |  6383E18C8E9ED3D6  |     BG        |
|         GenericWaypoint_10          | Waypoints for walking/bike paths |  0000000000064AD0  |  6383E18C8E9ED3D6  |    BG       |
|         GenericWaypoint_11          | Waypoints for walking/bike paths |  0000000000064AD1  |  6383E18C8E9ED3D6  |    BG       |
|         GenericWaypoint_12          | Waypoints for walking/bike paths |  0000000000064AD2  |  6383E18C8E9ED3D6  |     BG       |
|         GenericWaypoint_13          | Waypoints for walking/bike paths |  0000000000064AD3  |  6383E18C8E9ED3D6  |    BG       |
|         GenericWaypoint_14          | Waypoints for walking/bike paths |  0000000000064AD4  |  6383E18C8E9ED3D6  |    BG        |
|         GenericWaypoint_15          | Waypoints for walking/bike paths |  0000000000064AD5  |  6383E18C8E9ED3D6  |   BG       |
|         GenericWaypoint_16          | Waypoints for walking/bike paths |  0000000000064AD6  |  6383E18C8E9ED3D6  |     BG      |
|         GenericWaypoint_17          | Waypoints for walking/bike paths |  0000000000064AD7  |  6383E18C8E9ED3D6  |     BG       |
|         GenericWaypoint_18          | Waypoints for walking/bike paths |  0000000000064AD8  |  6383E18C8E9ED3D6  |     BG        |
|     groupWalkingTrail_00_start01    | Starting Point for walking paths |  000000000005150A  |  6383E18C8E9ED3D6  | EP13  |
|         groupWalkingTrail_01        |   Waypoints for walking paths    |  000000000005150B  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_02        |   Waypoints for walking paths    |  000000000005150C  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_03        |   Waypoints for walking paths    |  000000000005150D  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_04        |   Waypoints for walking paths    |  000000000005150E  |  6383E18C8E9ED3D6  | EP13  |
|         groupWalkingTrail_05        |   Waypoints for walking paths    |  000000000005150F  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_06        |   Waypoints for walking paths    |  0000000000051510  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_07        |   Waypoints for walking paths    |  0000000000051511  |  6383E18C8E9ED3D6  |  EP13  |
|     groupWalkingTrail_08_start02    | Starting Point for walking paths |  0000000000051512  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_09        |   Waypoints for walking paths    |  0000000000051513  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_10        |   Waypoints for walking paths    |  0000000000051514  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_11        |   Waypoints for walking paths    |  0000000000051515  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_12        |   Waypoints for walking paths    |  0000000000051516  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_13        |   Waypoints for walking paths    |  0000000000051517  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_14        |   Waypoints for walking paths    |  0000000000051518  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_15        |   Waypoints for walking paths    |  0000000000051519  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_16        |   Waypoints for walking paths    |  000000000005151A  |  6383E18C8E9ED3D6  | EP13  |
|         groupWalkingTrail_17        |   Waypoints for walking paths    |  000000000005151B  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_18        |   Waypoints for walking paths    |  000000000005151C  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_19        |   Waypoints for walking paths    |  000000000005151D  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_20        |   Waypoints for walking paths    |  000000000005151E  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_21        |   Waypoints for walking paths    |  000000000005151F  |  6383E18C8E9ED3D6  |  EP13  |
|     groupWalkingTrail_22_start03    | Starting Point for walking paths |  0000000000051520  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_23        |   Waypoints for walking paths    |  0000000000051521  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_24        |   Waypoints for walking paths    |  0000000000051522  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_25        |   Waypoints for walking paths    |  0000000000051523  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_26        |   Waypoints for walking paths    |  0000000000051524  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_27        |   Waypoints for walking paths    |  0000000000051525  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_28        |   Waypoints for walking paths    |  0000000000051526  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_29        |   Waypoints for walking paths    |  00000000000515E8  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_30        |   Waypoints for walking paths    |  00000000000515E9  |  6383E18C8E9ED3D6  |  EP13  |
|         groupWalkingTrail_31        |   Waypoints for walking paths    |  00000000000515EA  |  6383E18C8E9ED3D6  | EP13  |
|         groupWalkingTrail_32        |   Waypoints for walking paths    |  00000000000515EB  |  6383E18C8E9ED3D6  |  EP13  |
|            hikingTrail_00           |    Waypoints for hiking paths    |  000000000003D50A  |  6383E18C8E9ED3D6  |   EP10|
|            hikingTrail_01           |    Waypoints for hiking paths    |  000000000003D51C  |  6383E18C8E9ED3D6  |   EP10 |
|            hikingTrail_02           |    Waypoints for hiking paths    |  000000000003D51D  |  6383E18C8E9ED3D6  |   EP10 |
|            hikingTrail_03           |    Waypoints for hiking paths    |  000000000003D51E  |  6383E18C8E9ED3D6  |   EP10 |
|            hikingTrail_04           |    Waypoints for hiking paths    |  000000000003D51F  |  6383E18C8E9ED3D6  |   EP10   |
|            hikingTrail_05           |    Waypoints for hiking paths    |  000000000003D520  |  6383E18C8E9ED3D6  |   EP10   |
|            hikingTrail_06           |    Waypoints for hiking paths    |  000000000003D521  |  6383E18C8E9ED3D6  |   EP10    |
|            hikingTrail_07           |    Waypoints for hiking paths    |  000000000003D522  |  6383E18C8E9ED3D6  |   EP10    |
|            hikingTrail_08           |    Waypoints for hiking paths    |  000000000003D523  |  6383E18C8E9ED3D6  |   EP10  |
|            hikingTrail_09           |    Waypoints for hiking paths    |  000000000003D524  |  6383E18C8E9ED3D6  |   EP10    |
|            hikingTrail_10           |    Waypoints for hiking paths    |  000000000003D525  |  6383E18C8E9ED3D6  |   EP10    |
|      hikingTrail_12_CaveStatue      |                                  |  000000000003D722  |  6383E18C8E9ED3D6  |   EP10   |
|        hikingTrail_CaveShrine       |                                  |  000000000003ECCB  |  6383E18C8E9ED3D6  |   EP10    |
|      hikingTrail_11_NaturalAre      |                                  |  000000000003D721  |  6383E18C8E9ED3D6  |   EP10    |
|     hikingTrail_13_MountainTemple   |                                  |  000000000003D723  |  6383E18C8E9ED3D6  |   EP10    |
|         hikingTrail_Cemetery        |                                  |  000000000003ECD3  |  6383E18C8E9ED3D6  |   EP10   |
|       hikingTrail_BambooForest      |                                  |  000000000003ECD2  |  6383E18C8E9ED3D6  |   EP10    |
|          hikingTrail_Shrine         |                                  |  000000000003ECCE  |  6383E18C8E9ED3D6  |   EP10    |
