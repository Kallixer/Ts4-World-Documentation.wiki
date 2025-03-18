> Type: 0xFCB1A1E4

> Contains: LotID

*Data for different spawnpoints, OceanEntryPoints, Stairs in world etc. Also a list of all lots in the world linking them to a World Landing Strip*

Related: [[Footprint]], [[World Landing Strip]] 

- All lots link to the same World Landing Strip

### Data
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
### Types of Locators for Lot:\*\*\*\*\*\*

|                 Type                |           Description            |     Hash IDs       |    FootprintKey    |
| :---------------------------------: | :------------------------------: | :----------------: | :----------------: |
|       Spawner_VisitorArrival        |      Spawnpoint for Arrival      |  00000000000062B5  |  D1E4927DCBFD4DBA  |
|           Spawner_Arrival           |   Spawnpoint for Player Arrival  |  00000000000062B2  |  68AD31F2CEF11600  |

---
### Types of Objects2 for Lot:0

|                 Type                |           Description            |     Hash IDs       |    FootprintKey    |
| :---------------------------------: | :------------------------------: | :----------------: | :----------------: |
|           WB_stairArch_01           |  Staircase Entry Point for Sims  |  0000000000038896  |  3F6D069932E62E79  |



### Types of Locators for Lot:0

|                 Type                |           Description            |     Hash IDs       |    FootprintKey    | Pack Restriction |
| :---------------------------------: | :------------------------------: | :----------------: | :----------------: | :--------------: |
|           OceanEntryPoint           | Point where sim can enter ocean  |  0000000000032E57  |  0000000000032E57  |     Base Game    |
|       Spawner_VisitorArrival        |      Spawnpoint for Arrival      |  00000000000062B5  |  D1E4927DCBFD4DBA  |     Base Game    |
|           Spawner_Arrival           |   Spawnpoint for Player Arrival  |  00000000000062B2  |  68AD31F2CEF11600  |     Base Game    |
|           Spawner_Walkby            |      Spawnpoint for walkbys      |  00000000000062B3  |  B5D254556E6E5E05  |     Base Game    |
|         Spawner_RearWalkby          |                                  |  00000000000062B4  |  93C661BEB332679B  |     Base Game    |
| Spawner_Organizations_SecretSociety |                                  |  0000000000039C77  |  9CAA00C1130048D2  | EP08 - Discover University |
|   Spawner_Walkby_SportsShellEP08    |                                  |  000000000003924B  |  B5D254556E6E5E05  | EP08 - Discover University |
|   Spawner_Organizations_ArtsPark    |                                  |  0000000000039D1D  |  9CAA00C1130048D2  | EP08 - Discover University |
|   Spawner_Organizations_ArtsQuad    |                                  |  0000000000039C6E  |  9CAA00C1130048D2  | EP08 - Discover University |
|  Spawner_Organizations_ScienceQuad  |                                  |  0000000000039C75  |  9CAA00C1130048D2  | EP08 - Discover University |
|    Spawner_CottageWorld_Foxhole     |                                  |  00000000000452E0  |  9CAA00C1130048D2  | EP 11 - Cottage Living |
|  Spawner_CottageWorld_CritterTender |                                  |  00000000000452E1  |  9CAA00C1130048D2  | EP 11 - Cottage Living |
|            Spawner_Pier             |                                  |  000000000004FA0E  |  9CAA00C1130048D2  | EP12 - High School Years |
|       spawner_Walkby_Shell_01       |                                  |  0000000000051080  |  9CAA00C1130048D2  |     Base Game    |
|      Spawner_EP18World_ShadyNPC     |                                  |  000000000006C356  |  9CAA00C1130048D2  | EP18 - Businesses & Hobbies |
|         Spawner_MagicPortal         |                                  |  00000000000379EE  |  68AD31F2CEF11600  | GP08 - Realm of Magic |
|   Spawner_Batuu_Patrol_FirstOrder   |                                  |  000000000003D05E  |  9CAA00C1130048D2  | GP09 - Star Wars |
| Spawner_Batuu_FOOutpost_HoldingCell |                                  |  000000000003C880  |  9CAA00C1130048D2  | GP09 - Star Wars |
|      Spawner_Batuu_NPC_LTAgnon      |                                  |  000000000003C820  |  9CAA00C1130048D2  | GP09 - Star Wars |
|  Spawner_Batuu_Patrol_Resistance_1  |                                  |  000000000003D05F  |  9CAA00C1130048D2  | GP09 - Star Wars |
|  Spawner_Batuu_Patrol_Resistance_2  |                                  |  000000000003D060  |  9CAA00C1130048D2  | GP09 - Star Wars |
|     Spawner_Batuu_NPC_ViMoradi      |                                  |  000000000003C81F  |  9CAA00C1130048D2  | GP09 - Star Wars |
|  Spawner_Arrival_HighResistanceRep  |                                  |  000000000003D18C  |  9CAA00C1130048D2  | GP09 - Star Wars |
|          Spawner_Starship           |                                  |  000000000003C6F4  |  9CAA00C1130048D2  | GP09 - Star Wars |
| Spawner_Batuu_MainStrip_FO_Entrance |                                  |  000000000003C881  |  9CAA00C1130048D2  | GP09 - Star Wars |
|       Spawner_Batuu_Dwelling        |                                  |  000000000003C6C6  |  9CAA00C1130048D2  | GP09 - Star Wars |
|       Spawner_WolfTown_Greg         |                                  |  000000000004C532  |  9CAA00C1130048D2  | GP12 - Werewolves |
|     communityBoardObjectLocator     |                                  |  000000000005858C  |  6383E18C8E9ED3D6  | EP14 - Horse Ranch |
|         GenericWaypoint_00          | Waypoints for walking/bike paths |  0000000000064ABC  |  6383E18C8E9ED3D6  |     Base Game    |
|         GenericWaypoint_01          | Waypoints for walking/bike paths |  0000000000064AC1  |  6383E18C8E9ED3D6  |     Base Game    |
|         GenericWaypoint_02          | Waypoints for walking/bike paths |  0000000000064ABD  |  6383E18C8E9ED3D6  |     Base Game    |
|         GenericWaypoint_03          | Waypoints for walking/bike paths |  0000000000064ABE  |  6383E18C8E9ED3D6  |     Base Game    |
|         GenericWaypoint_04          | Waypoints for walking/bike paths |  0000000000064ABF  |  6383E18C8E9ED3D6  |     Base Game    |
|         GenericWaypoint_05          | Waypoints for walking/bike paths |  0000000000064AC0  |  6383E18C8E9ED3D6  |     Base Game    |
|         GenericWaypoint_06          | Waypoints for walking/bike paths |  0000000000064ACC  |  6383E18C8E9ED3D6  |     Base Game    |
|         GenericWaypoint_07          | Waypoints for walking/bike paths |  0000000000064ACD  |  6383E18C8E9ED3D6  |     Base Game    |
|         GenericWaypoint_08          | Waypoints for walking/bike paths |  0000000000064ACE  |  6383E18C8E9ED3D6  |     Base Game    |
|         GenericWaypoint_09          | Waypoints for walking/bike paths |  0000000000064ACF  |  6383E18C8E9ED3D6  |     Base Game    |
|         GenericWaypoint_10          | Waypoints for walking/bike paths |  0000000000064AD0  |  6383E18C8E9ED3D6  |     Base Game    |
|         GenericWaypoint_11          | Waypoints for walking/bike paths |  0000000000064AD1  |  6383E18C8E9ED3D6  |     Base Game    |
|         GenericWaypoint_12          | Waypoints for walking/bike paths |  0000000000064AD2  |  6383E18C8E9ED3D6  |     Base Game    |
|         GenericWaypoint_13          | Waypoints for walking/bike paths |  0000000000064AD3  |  6383E18C8E9ED3D6  |     Base Game    |
|         GenericWaypoint_14          | Waypoints for walking/bike paths |  0000000000064AD4  |  6383E18C8E9ED3D6  |     Base Game    |
|         GenericWaypoint_15          | Waypoints for walking/bike paths |  0000000000064AD5  |  6383E18C8E9ED3D6  |     Base Game    |
|         GenericWaypoint_16          | Waypoints for walking/bike paths |  0000000000064AD6  |  6383E18C8E9ED3D6  |     Base Game    |
|         GenericWaypoint_17          | Waypoints for walking/bike paths |  0000000000064AD7  |  6383E18C8E9ED3D6  |     Base Game    |
|         GenericWaypoint_18          | Waypoints for walking/bike paths |  0000000000064AD8  |  6383E18C8E9ED3D6  |     Base Game    |
|     groupWalkingTrail_00_start01    | Starting Point for walking paths |  000000000005150A  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_01        |   Waypoints for walking paths    |  000000000005150B  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_02        |   Waypoints for walking paths    |  000000000005150C  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_03        |   Waypoints for walking paths    |  000000000005150D  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_04        |   Waypoints for walking paths    |  000000000005150E  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_05        |   Waypoints for walking paths    |  000000000005150F  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_06        |   Waypoints for walking paths    |  0000000000051510  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_07        |   Waypoints for walking paths    |  0000000000051511  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|     groupWalkingTrail_08_start02    | Starting Point for walking paths |  0000000000051512  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_09        |   Waypoints for walking paths    |  0000000000051513  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_10        |   Waypoints for walking paths    |  0000000000051514  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_11        |   Waypoints for walking paths    |  0000000000051515  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_12        |   Waypoints for walking paths    |  0000000000051516  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_13        |   Waypoints for walking paths    |  0000000000051517  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_14        |   Waypoints for walking paths    |  0000000000051518  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_15        |   Waypoints for walking paths    |  0000000000051519  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_16        |   Waypoints for walking paths    |  000000000005151A  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_17        |   Waypoints for walking paths    |  000000000005151B  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_18        |   Waypoints for walking paths    |  000000000005151C  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_19        |   Waypoints for walking paths    |  000000000005151D  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_20        |   Waypoints for walking paths    |  000000000005151E  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_21        |   Waypoints for walking paths    |  000000000005151F  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|     groupWalkingTrail_22_start03    | Starting Point for walking paths |  0000000000051520  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_23        |   Waypoints for walking paths    |  0000000000051521  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_24        |   Waypoints for walking paths    |  0000000000051522  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_25        |   Waypoints for walking paths    |  0000000000051523  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_26        |   Waypoints for walking paths    |  0000000000051524  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_27        |   Waypoints for walking paths    |  0000000000051525  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_28        |   Waypoints for walking paths    |  0000000000051526  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_29        |   Waypoints for walking paths    |  00000000000515E8  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_30        |   Waypoints for walking paths    |  00000000000515E9  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_31        |   Waypoints for walking paths    |  00000000000515EA  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|         groupWalkingTrail_32        |   Waypoints for walking paths    |  00000000000515EB  |  6383E18C8E9ED3D6  | EP13 - Growing Together |
|            hikingTrail_00           |    Waypoints for hiking paths    |  000000000003D50A  |  6383E18C8E9ED3D6  |   EP10 - Snowy Escape   |
|            hikingTrail_01           |    Waypoints for hiking paths    |  000000000003D51C  |  6383E18C8E9ED3D6  |   EP10 - Snowy Escape   |
|            hikingTrail_02           |    Waypoints for hiking paths    |  000000000003D51D  |  6383E18C8E9ED3D6  |   EP10 - Snowy Escape   |
|            hikingTrail_03           |    Waypoints for hiking paths    |  000000000003D51E  |  6383E18C8E9ED3D6  |   EP10 - Snowy Escape   |
|            hikingTrail_04           |    Waypoints for hiking paths    |  000000000003D51F  |  6383E18C8E9ED3D6  |   EP10 - Snowy Escape   |
|            hikingTrail_05           |    Waypoints for hiking paths    |  000000000003D520  |  6383E18C8E9ED3D6  |   EP10 - Snowy Escape   |
|            hikingTrail_06           |    Waypoints for hiking paths    |  000000000003D521  |  6383E18C8E9ED3D6  |   EP10 - Snowy Escape   |
|            hikingTrail_07           |    Waypoints for hiking paths    |  000000000003D522  |  6383E18C8E9ED3D6  |   EP10 - Snowy Escape   |
|            hikingTrail_08           |    Waypoints for hiking paths    |  000000000003D523  |  6383E18C8E9ED3D6  |   EP10 - Snowy Escape   |
|            hikingTrail_09           |    Waypoints for hiking paths    |  000000000003D524  |  6383E18C8E9ED3D6  |   EP10 - Snowy Escape   |
|            hikingTrail_10           |    Waypoints for hiking paths    |  000000000003D525  |  6383E18C8E9ED3D6  |   EP10 - Snowy Escape   |
|      hikingTrail_12_CaveStatue      |                                  |  000000000003D722  |  6383E18C8E9ED3D6  |   EP10 - Snowy Escape   |
|        hikingTrail_CaveShrine       |                                  |  000000000003ECCB  |  6383E18C8E9ED3D6  |   EP10 - Snowy Escape   |
|      hikingTrail_11_NaturalAre      |                                  |  000000000003D721  |  6383E18C8E9ED3D6  |   EP10 - Snowy Escape   |
|     hikingTrail_13_MountainTemple   |                                  |  000000000003D723  |  6383E18C8E9ED3D6  |   EP10 - Snowy Escape   |
|         hikingTrail_Cemetery        |                                  |  000000000003ECD3  |  6383E18C8E9ED3D6  |   EP10 - Snowy Escape   |
|       hikingTrail_BambooForest      |                                  |  000000000003ECD2  |  6383E18C8E9ED3D6  |   EP10 - Snowy Escape   |
|          hikingTrail_Shrine         |                                  |  000000000003ECCE  |  6383E18C8E9ED3D6  |   EP10 - Snowy Escape   |
