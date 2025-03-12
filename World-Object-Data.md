> Type: 0xFCB1A1E4

> Contains: LotID

*Data for different spawnpoints, OceanEntryPoints, Stairs in world etc. Also a list of all lots in the world linking them to a World Landing Strip*

Related: [[Footprint]], [[World Landing Strip]] 

- All lots link to the same World Landing Strip

---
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
			Objects: [List]
			Objects2: [List]
			ObjectsNoScript: [List]
			U1:
	Version: Resource Version

---
### Types of Locators for Lot:\*\*\*\*\*\*

|          Type          | Description |
| :--------------------: | :---------: |
| Spawner_VisitorArrival |             |
|    Spawner_Visitor     |             |



---
### Types of Objects2 for Lot:0

|                 Type                |           Description            |     Hash IDs       |    FootprintKey    |
| :---------------------------------: | :------------------------------: | :----------------: | :----------------: |
|           WB_stairArch_01           |  Staircase Identifier for Sims   |  0000000000038896  |  3F6D069932E62E79  |



### Types of Locators for Lot:0

|                 Type                |           Description            |     Hash IDs       |    FootprintKey    |
| :---------------------------------: | :------------------------------: | :----------------: | :----------------: |
|           OceanEntryPoint           | Point where sim can enter ocean  |  0000000000032E57  |  0000000000032E57  |
|           Spawner_Walkby            |      Spawnpoint for walkbys      |  00000000000062B3  |  B5D254556E6E5E05  |
|         Spawner_RearWalkby          |                                  |  00000000000062B4  |  93C661BEB332679B  |
| Spawner_Organizations_SecretSociety |                                  |  0000000000039C77  |  9CAA00C1130048D2  |
|         GenericWaypoint_00          | Waypoints for walking/bike paths |  0000000000064ABC  |  6383E18C8E9ED3D6  |
|         GenericWaypoint_01          | Waypoints for walking/bike paths |  0000000000064AC1  |  6383E18C8E9ED3D6  |
|         GenericWaypoint_02          | Waypoints for walking/bike paths |  0000000000064ABD  |  6383E18C8E9ED3D6  |
|         GenericWaypoint_03          | Waypoints for walking/bike paths |  0000000000064ABE  |  6383E18C8E9ED3D6  |
|         GenericWaypoint_04          | Waypoints for walking/bike paths |  0000000000064ABF  |  6383E18C8E9ED3D6  |
|         GenericWaypoint_05          | Waypoints for walking/bike paths |  0000000000064AC0  |  6383E18C8E9ED3D6  |
|         GenericWaypoint_06          | Waypoints for walking/bike paths |  0000000000064ACC  |  6383E18C8E9ED3D6  |
|         GenericWaypoint_07          | Waypoints for walking/bike paths |  0000000000064ACD  |  6383E18C8E9ED3D6  |
|         GenericWaypoint_08          | Waypoints for walking/bike paths |  0000000000064ACE  |  6383E18C8E9ED3D6  |
|         GenericWaypoint_09          | Waypoints for walking/bike paths |  0000000000064ACF  |  6383E18C8E9ED3D6  |
|         GenericWaypoint_10          | Waypoints for walking/bike paths |  0000000000064AD0  |  6383E18C8E9ED3D6  |
|         GenericWaypoint_11          | Waypoints for walking/bike paths |  0000000000064AD1  |  6383E18C8E9ED3D6  |
|         GenericWaypoint_12          | Waypoints for walking/bike paths |  0000000000064AD2  |  6383E18C8E9ED3D6  |
|         GenericWaypoint_13          | Waypoints for walking/bike paths |  0000000000064AD3  |  6383E18C8E9ED3D6  |
|         GenericWaypoint_14          | Waypoints for walking/bike paths |  0000000000064AD4  |  6383E18C8E9ED3D6  |
|         GenericWaypoint_15          | Waypoints for walking/bike paths |  0000000000064AD5  |  6383E18C8E9ED3D6  |
|         GenericWaypoint_16          | Waypoints for walking/bike paths |  0000000000064AD6  |  6383E18C8E9ED3D6  |
|         GenericWaypoint_17          | Waypoints for walking/bike paths |  0000000000064AD7  |  6383E18C8E9ED3D6  |
|         GenericWaypoint_18          | Waypoints for walking/bike paths |  0000000000064AD8  |  6383E18C8E9ED3D6  |
|     groupWalkingTrail_00_start01    | Starting Point for walking paths |  000000000005150A  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_01        |   Waypoints for walking paths    |  000000000005150B  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_02        |   Waypoints for walking paths    |  000000000005150C  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_03        |   Waypoints for walking paths    |  000000000005150D  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_04        |   Waypoints for walking paths    |  000000000005150E  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_05        |   Waypoints for walking paths    |  000000000005150F  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_06        |   Waypoints for walking paths    |  0000000000051510  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_07        |   Waypoints for walking paths    |  0000000000051511  |  6383E18C8E9ED3D6  |
|     groupWalkingTrail_08_start02    | Starting Point for walking paths |  0000000000051512  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_09        |   Waypoints for walking paths    |  0000000000051513  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_10        |   Waypoints for walking paths    |  0000000000051514  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_11        |   Waypoints for walking paths    |  0000000000051515  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_12        |   Waypoints for walking paths    |  0000000000051516  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_13        |   Waypoints for walking paths    |  0000000000051517  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_14        |   Waypoints for walking paths    |  0000000000051518  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_15        |   Waypoints for walking paths    |  0000000000051519  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_16        |   Waypoints for walking paths    |  000000000005151A  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_17        |   Waypoints for walking paths    |  000000000005151B  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_18        |   Waypoints for walking paths    |  000000000005151C  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_19        |   Waypoints for walking paths    |  000000000005151D  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_20        |   Waypoints for walking paths    |  000000000005151E  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_21        |   Waypoints for walking paths    |  000000000005151F  |  6383E18C8E9ED3D6  |
|     groupWalkingTrail_22_start03    | Starting Point for walking paths |  0000000000051520  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_23        |   Waypoints for walking paths    |  0000000000051521  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_24        |   Waypoints for walking paths    |  0000000000051522  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_25        |   Waypoints for walking paths    |  0000000000051523  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_26        |   Waypoints for walking paths    |  0000000000051524  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_27        |   Waypoints for walking paths    |  0000000000051525  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_28        |   Waypoints for walking paths    |  0000000000051526  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_29        |   Waypoints for walking paths    |  00000000000515E8  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_30        |   Waypoints for walking paths    |  00000000000515E9  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_31        |   Waypoints for walking paths    |  00000000000515EA  |  6383E18C8E9ED3D6  |
|         groupWalkingTrail_32        |   Waypoints for walking paths    |  00000000000515EB  |  6383E18C8E9ED3D6  |
