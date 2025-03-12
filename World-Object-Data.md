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
### Types of Locators for Lot:0

|        Type        |           Description            |     Hash IDs       |    FootprintKey    |
| :----------------: | :------------------------------: | :----------------: | :----------------: |
|  OceanEntryPoint   | Point where sim can enter ocean  |  0000000000032E57  |  0000000000032E57  |
|   Spawner_Walkby   |      Spawnpoint for walkbys      |  00000000000062B3  |  B5D254556E6E5E05  |
| Spawner_RearWalkby |                                  |  00000000000062B4  |  93C661BEB332679B  |
| GenericWaypoint_00 | Waypoints for walking/bike paths |  0000000000064ABC  |  6383E18C8E9ED3D6  |
| GenericWaypoint_01 | Waypoints for walking/bike paths |  0000000000064AC1  |  6383E18C8E9ED3D6  |
| GenericWaypoint_02 | Waypoints for walking/bike paths |  0000000000064ABD  |  6383E18C8E9ED3D6  |
| GenericWaypoint_03 | Waypoints for walking/bike paths |  0000000000064ABE  |  6383E18C8E9ED3D6  |
| GenericWaypoint_04 | Waypoints for walking/bike paths |  0000000000064ABF  |  6383E18C8E9ED3D6  |
| GenericWaypoint_05 | Waypoints for walking/bike paths |  0000000000064AC0  |  6383E18C8E9ED3D6  |
| GenericWaypoint_06 | Waypoints for walking/bike paths |  0000000000064ACC  |  6383E18C8E9ED3D6  |
| GenericWaypoint_07 | Waypoints for walking/bike paths |  0000000000064ACD  |  6383E18C8E9ED3D6  |
| GenericWaypoint_08 | Waypoints for walking/bike paths |  0000000000064ACE  |  6383E18C8E9ED3D6  |
| GenericWaypoint_09 | Waypoints for walking/bike paths |  0000000000064ACF  |  6383E18C8E9ED3D6  |
| GenericWaypoint_10 | Waypoints for walking/bike paths |  0000000000064AD0  |  6383E18C8E9ED3D6  |
| GenericWaypoint_11 | Waypoints for walking/bike paths |  0000000000064AD1  |  6383E18C8E9ED3D6  |
| GenericWaypoint_12 | Waypoints for walking/bike paths |  0000000000064AD2  |  6383E18C8E9ED3D6  |
| GenericWaypoint_13 | Waypoints for walking/bike paths |  0000000000064AD3  |  6383E18C8E9ED3D6  |
| GenericWaypoint_14 | Waypoints for walking/bike paths |  0000000000064AD4  |  6383E18C8E9ED3D6  |
| GenericWaypoint_15 | Waypoints for walking/bike paths |  0000000000064AD5  |  6383E18C8E9ED3D6  |
| GenericWaypoint_16 | Waypoints for walking/bike paths |  0000000000064AD6  |  6383E18C8E9ED3D6  |
| GenericWaypoint_17 | Waypoints for walking/bike paths |  0000000000064AD7  |  6383E18C8E9ED3D6  |
| GenericWaypoint_18 | Waypoints for walking/bike paths |  0000000000064AD8  |  6383E18C8E9ED3D6  |