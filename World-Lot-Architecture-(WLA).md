> **Type:** 0x12952634

*Contains all architectural elements on a lot. This means all non-object parts like walls and roofs.*
- This is not a direct translation of what in game appears on an *unfurnished lot* as vegetation, columns etc still are considered objects by the game.
	- Stairs are however a hybrid-object and exists both as an object in WLO and in StairsData in WLA. They're connected via the ObjectID here in WLA.
- Is the "sister" file to World Lot Objects

Related; [[World Lot Objects (WLO)]]

## Resource Table
*A list of ResourceKey Types appearing in WLA*

|          Type           |  Description   | Found in  |                ...also in                 |                ...also in                 |       ...also in       |     ...also in      |
| :---------------------: | :------------: | :-------: | :---------------------------------------: | :---------------------------------------: | :--------------------: | :-----------------: |
| 0xD5F0F921 |      Wall      | Resources |           X69C99784 (KeyList1)            | WallBlocksResource (BuildItemsDefinition) | StairsBlocks (WallKey) | Roof Data (Wallkey) |
| 0x9F5CFF10 | Style Category | Resources |           X2081B4E6 (StyleKey)            |                                           |                        |                     |
| 0x0418FE2A |     Fence      | Resources |           X69C99784 (KeyList2)            | WallBlocksResource (BuildItemsDefinition) |                        |                     |
| 0x3F0C529A |    Spandrel    | Resources |           X69C99784 (KeyList2)            | WallBlocksResource (BuildItemsDefinition) |                        |                     |
| 0x9151E6BC |   Half Wall    | Resources |           X69C99784 (KeyList2)            | WallBlocksResource (BuildItemsDefinition) |                        |                     |
| 0xB4F762C9 |     Floor      | Resources |               FloorKeyList                |                                           |                        |                     |
| 0x91EDBD3E |    RoofKey     | Resources |            Roof Data (RoofKey)            |                                           |                        |                     |
| 0xB0311D0F |   Roof Trim    | Resources |          Roof Data (RoofTrimKey)          |                                           |                        |                     |
| 0xF1EDBD86 |  Roof Pattern  | Resources |        Roof Data (RoofPatternKey)         |                                           |                        |                     |
| 0x84C23219 | Exterior Trim  | Resources | WallBlocksResource (BuildItemsDefinition) |                                           |                        |                     |
| 0x2FAE983E |   Foundation   | Resources | WallBlocksResource (BuildItemsDefinition) |                                           |                        |                     |
| 0xA057811C |     Frieze     | Resources | WallBlocksResource (BuildItemsDefinition) |                                           |                        |                     |
| 0x9A20CD1C |     Stair      | Resources |         StairsBlocks (StairsKey)          |                                           |                        |                     |
| 0x1C1CF1F7 | Stair Railing  | Resources |         StairsBlocks (RailingKey)         |                                           |                        |                     |

<br>
<br>
<br>


## Resources

> **Type:** 0x0918E671

*ResourceKey List*

- Does not need to be populated for file to function/textures to appear.

### Data
	Keys: [List]
		(Every entry is a texture Resource Key)
<br>
<br>
<br>



## [] 1DE7B2AC

> **Type:** 0x1DE7B2AC

> **Contains:** WLA Map

*Related to flooring*
<br>
<br>
<br>



## StairsData

> **Type:** 0x0B188259

*Stair/Ladder definitions*

- Set RailingKey to null/zero to remove railing
- Set WallKey to null/zero to remove the wall from the stairs


### Data:
	B1:
	LadderBlocks: [List]
		(Same structure as StairsBlocks? Probably a lot unused)
	StairsBlocks: [List]
		B1:
		B2: Width
		B3:
		B4: Platform On/Off
		F1: (Unsure) Position/Rotation
		F2: (Unsure) Length from edge of lot -> start of stairs
		F3: (Unsure) Position/Rotation
		F4: (Unsure) Length from edge of lot -> end of stairs
		F5:
		F6:
		I1:
		I2:
		ID: Stairs ID in WLA
		Items: [List]
		RailingKey: (ResourceKey)
		StairsKey: (ResourceKey)
		StairsObjectID: (Unsure) Stairs object ID in WLO
		U1:
		WallKey: (ResourceKey)
		X2:
		X3:
	Version: Resource Version
<br>
<br>
<br>



## [] 251D6FDC

> **Type:** 251D6FDC

> **Contains:** WLA Map

 *Map related to flooring placement*
<br>
<br>
<br>



## X2081B4E6

> **Type:** 0x2081B4E6

*Meta Data for lot, Wall Heights and Level Offset*

Related; See bottom of the page

### Data
	B1:
	B2:
	BList:
	BlueprintInstance:
	F1:
	F2:
	F3: Determines original tag on the gallery. 0 = No tag, 3 = "Orginal By [USER]"
	FList2: [List] (Controls level offset down. An entry will move the floor down one level)
	Items: [List] (? Affects lot pricing)
	StyleKey: (Unused)
	U1:
	UserID1: 
		Flags:
		UserID
	UserID2:
		Flags:
		UserID
	UserInfo2:
		UserIdentifier:
			Flags:
			UserID:
		UserInfoU1:
		Username
	UserName1:
	UserName2:
	Version: Resource Version
	WallHeights: [List]
		See link above
<br>
<br>
<br>



## [] 251D6FDC

> **Type:** 0x251D6FDC

> **Contains:** WLA Map

 *Related to flooring*
<br>
<br>
<br>



## TerrainPaintLayersResource

> **Type:** 0x2D173F89 

*Terrain paint data and mask*


### Data
	Height: 
	Layers1: [List] Used by lots created *before* terrain tools
	Layers2: [List] Used by lots created *after* terrain tools
		B1:
		MaskInfo: Map of terrain paint (placement)
		Terrainpaint: (ResourceKey for terrain paint)
		U1:
	Version: Resource Version
	Width:
<br>
<br>
<br>



## [] 3E0A3111

> **Type:** 0x3E0A3111

> **Contains:** WLA Map
<br>
<br>
<br>



## [] 42F8F4BA

> **Type:** 0x42F8F4BA

> **Contains:** WLA Map
<br>
<br>
<br>



## Lot Size

> **Type:** 0x44E749F6

*Lot Diameters*

###### **Data:**
	D: Depth
	H: Height
	Version: Resource Version
	W: Width
<br>
<br>
<br>



## X49B12B23

> **Type:** 0x49B12B23

###### **Data:**
	F1:
	Version: Resource Version
<br>
<br>
<br>



## [] 65859EB2

> **Type:** 0x65859EB2

> **Contains:** WLA Map
<br>
<br>
<br>



## [] 659EFBF4

> **Type:** 0x659EFBF4

> **Contains:** WLA Map
<br>
<br>
<br>



## X69C99784

> **Type:** 0x69C99784

 *Lists of resources used on lot*

### Data
	KeyList1: [List] (Some ResourceKeys)
	KeyList2: [List] (Some ResourceKeys)
	KeyList3: [List]
	List1: [List]
	List2: [List]
	List3: [List]
	List4: [List]
	UB:
<br>
<br>
<br>



## UnknownResource

> **Type:** 0x72187564

*Not Decoded. New with Businesses & Hobbies*
<br>
<br>
<br>



## WallCutoutResource

> **Type:** 0x7B36E0D3

 Related; WallBlocksResource

### Data
	Items: [List]
	Version: Resource Version
<br>
<br>
<br>



## PondPoolData

> **Type:** 0x826C8B59

*Seemingly unused?*

### Data
	Items: [List]
	Version: Resource Version
<br>
<br>
<br>



## X881171F6

> **Type:** 0x881171F6

### Data
	Items: [List]
	Version: Resource Version
<br>
<br>
<br>



## WallBlocksResource

> **Type:** 0x908C01C8

- Wall versions can be mismatched

### Data
	Items: [List]
		Entry:
			BlockID: Unique (in specific WLA) Wall Cluster ID
			WallInfo:
				B1;
				B2:
				B3:
				B4:
				BlockID: Same as above
				BuildItemsDefinitions: [List]
					(Entries are ResourceKeys and data for each wall texture)
				F1:
				F2:
				S1:
				Version: Wall/Resource Version
				WallSegments: [List] (Geometry for the Wall Cluster)
	U1:
	Version: Resource Version
<br>
<br>
<br>



## [] 90A9C827

> **Type:** 0x90A9C827

> **Contains:** WLA Map
<br>
<br>
<br>



## X9118FDFF (PlexResource)

> **Type:** 0x9118FDFF

 *Holds plex data for lot*

### Data
	B1:
	Items: [List]
		(List of plexes, in a room/walls form)
		(Every entry is a different plex)
	L1: [List]
		(Likely related to Small Businesses or plex system for that)
	U1:
	Version: Resource Version
<br>
<br>
<br>



## [] A276970B

> **Type:** 0xA276970B

> **Contains:** WLA Map 
<br>
<br>
<br>



## XA691F240
> **Type:** 0xA691F240

### Data
	L1:
<br>
<br>
<br>



## [] AB53B0C5
> **Type:** 0xAB53B0C5

> **Contains:** WLA Map 
<br>
<br>
<br>



## RoofData

> **Type:** 0xC3D98B48

*Data related to roofs*

### Data
	B1:
	Blanks: [List]
	Blocks: [List]
		Entry:
			B1:
			B2:
			Bytes: [List]
			F1:
			F2:
			F3:
			F4:
			F5:
			F6:
			F7:
			Points: [List]
			RoofKey: (ResourceKey)
			RoofPatternKey: (ResourceKey)
			RoofTrim1Key: (ResourceKey)
			RoofTrim2Key: (ResourceKey)
			U1:
			U2:
			WallKey: (ResourceKey)
	F1:
	RoofPatternKey: (ResourceKey)
	U1:
	Version: Resource Version
<br>
<br>
<br>



## [] C59B5293
> **Type:** 0xC59B5293

> **Contains:** WLA Map 
<br>
<br>
<br>



## XC9106475

> **Type:** 0xC9106475

### Data
	U1:
	Version: Resource Version
<br>
<br>
<br>



## [] D2AF154F
> **Type:** 0xD2AF154F

> **Contains:** WLA Map 
<br>
<br>
<br>




## TerrainHeightMap

> **Type:** 0xXE17A612D

*Affected by foundations*

##### **Data:
	Data: [List]
<br>
<br>
<br>




## [] XE6405EFA
> **Type:** 0xE6405EFA

> **Contains:** WLA Map 
<br>
<br>
<br>




## Venue Info

> **Type:** 0xE6BBD7DE

### Data
	HouseholdID: (Instance)
	RestaurantInfos: [List]
	S1:
	U1:
	VenueTuning: (Instance)
	Version: Resource Version
<br>
<br>
<br>




## XF22074AA

> **Type:** 0xF22074AA

### Data
	Items: [List]
		Entry:
			BlockID: (Unsure) Related to Wall Clusters?
			Data:
	Version: Resource Version
<br>
<br>
<br>




## FloorKeyList

> **Type:** 0xF8B7FD69

### Data
	Items: [List]
		Entry:
			Key: (ResourceKey)
			U1:
			U2:
	U1:
<br>
<br>
<br>




## XFAD4C271

> **Type:** 0xFAD4C271

*Holds data for modular pieces (curved foundations, curved pools. etc)*

- Every entry in Items: is a different modular piece

### Data
	Items: [List]
		Entry:
			B1:
			FenceKey: (ResourceKey)
			FloorKey: (ResourceKey)
			K5: (ResourceKey)
			ModularPieceKey: 
				(ResourceKey)
				S1:
			S1:
			SpandrelKey: (ResourceKey)
			U1:
			Wall1Key: (ResourceKey)
			Wall2Key: (ResourceKey)
	Version: Resource Version
<br>
<br>
<br>



# Explanations

## Wall Height
| **Number** | **Wall Height** |
| :--------: | :-------------: |
|     3      |       Low       |
|     4      |     Medium      |
|     5      |      High       |

| **Single** |        **Floor/Level**        |
| :--------: | :---------------------------: |
|    1st     | First level (can be basement) |
|    2nd     |         Second level          |
|    3rd     |          Third level          |

The levels is listed in a falling order, going from the bottom to the top