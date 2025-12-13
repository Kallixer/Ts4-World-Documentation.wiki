> **Type:** 0x1CC04273

Contains Lot ID and World ID.

*It defines where the lots appear on screen for a world in map view. The lot positions are defined in 3D space along with a camera that is used to transform lot positions to 2D screen space.*

| Table of Contents |            |            |            |       |      |
| :---------------: | :-------:  | :--------: | :-------:  |:---:  |:---: |
| [Data](https://github.com/Kallixer/Ts4-World-Documentation/wiki/Terrain-Data#data) | [Function of Values](https://github.com/Kallixer/Ts4-World-Documentation/wiki/Terrain-Data#function-of-values) | [Chunk Data](https://github.com/Kallixer/Ts4-World-Documentation/wiki/Terrain-Data#chunk-data) | [Color Map Data](https://github.com/Kallixer/Ts4-World-Documentation/wiki/Terrain-Data#color-map-data) | [Color Map Properties Data](https://github.com/Kallixer/Ts4-World-Documentation/wiki/Terrain-Data#color-map-properties-data) | [Terrain Sound Types](https://github.com/Kallixer/Ts4-World-Documentation/wiki/Terrain-Data#terrain-layer-sound-types) |

---
## **Data:**
	AspectRatio:
	CameraDirection:
	CameraPosition:
	FOV: Field of View
	LinkVersion:
	Lots:
		LotInfo:
			LotID:
			Position:
			RotY:
			Size:
			WorldID:
	Version: Resource Version

## Lot Info


## World Map List

|        World Map Instance      |        Region      |  Pack ID  |
| :----------------------------: |:-----------------: |:--------: |
|    EP01_AlienWorld_01.world    |   Willow Creek     | BG |
|    EP01_CivicCenter_01.world   |      Newcrest      | BG| 
|    EP01_CivicCenter_02.world   |    Oasis Springs   | BG|
|    EP01_Retails_01.world       | Magnolia Promenade | EP01|
|     EP01_ScienceLab.world      |     Windenburg     | EP02|
|     EP01_ScienceLab.world      |     San Myshuno    | EP03|
|     EP01_ScienceLab.world      |   Brindleton Bay   | EP04|
|     EP01_ScienceLab.world      |   Del Sol Valley   | EP06|
|     EP01_ScienceLab.world      |        Sulani      | EP07|
|     EP01_ScienceLab.world      |    Britechester    | EP08|
|     EP01_ScienceLab.world      |  Evergreen Harbor  | EP09|
|     EP01_ScienceLab.world      |    Mt. Komorebi    | EP10|
|     EP01_ScienceLab.world      |  Henford-on-Bagley | EP11|
|     EP01_ScienceLab.world      |     Copperdale     | EP12|
|     EP01_ScienceLab.world      |     San Sequoia    | EP13|
|     EP01_ScienceLab.world      |   Chestnut Ridge   | EP14|
|     EP01_ScienceLab.world      |       Tomarang     | EP15|
|     EP01_ScienceLab.world      |  Ciudad Enamorada  | EP16|
|     EP01_ScienceLab.world      |     Ravenwood      | EP17|
|     EP01_ScienceLab.world      |       Nordhaven    | EP18|
|     EP01_ScienceLab.world      |     Innisgreen     | EP19|
|     EP01_ScienceLab.world      |     Gibbi Point    | EP20|
|     EP01_ScienceLab.world      |    Granite Falls   | GP01|
|     EP01_ScienceLab.world      |  Forgotten Hollow  | GP04|
|     EP01_ScienceLab.world      |    Selvadorada     | GP06|
|     EP01_ScienceLab.world      |    StrangerVille   | GP07|
|     EP01_ScienceLab.world      |    Glimmerbrook    | GP08|
|     EP01_ScienceLab.world      |        Batuu       | GP09|
|     EP01_ScienceLab.world      |      Tartosa       | GP11|
|     EP01_ScienceLab.world      |    Moonwood Mill   | GP12|



## Binary Template

	//--------------------------------------
	// The Sims 4
	// Copyright 2016 Electronic Arts Inc. All rights reserved.
	//
	//--- 010 Editor v7.0.2 Binary Template
	// Resource Type: Binary template for World Map resource (type 0x1cc04273) Version 2
	//--------------------------------------

	//
	// ResourceKey
	//
	typedef struct
	{
		UINT64 instance <format=hex>;
		UINT32 type <format=hex>;
		UINT32 group <format=hex>;
	} ResourceKey <read=ReadResourceKey>;

	string ReadResourceKey(ResourceKey& key)
	{
		string s;
		SPrintf(s, "%08x:%08x:%016Lx", key.type, key.group, key.instance);
		return s;
	}

	//
	//  Context Data
	//
	typedef struct
	{
		UINT32 position <format=hex>;
		UINT32 length;
	} ObjectData;

	typedef struct
	{
		UINT32 mContextversion;

		if(mContextversion != 3)
		{
			Warning("Context data version 3 expected.");
			return -1;
		}

		UINT32 mPublicKeyCount;
		UINT32 mExternalKeyCount;
		UINT32 mDelayLoadKeyCount;
		UINT32 mObjectCount;
		
		if(mPublicKeyCount > 0)
		{
			ResourceKey mPublicObject[mPublicKeyCount];
		}
		if(mObjectCount-mPublicKeyCount > 0)
		{
			ResourceKey mPrivateObject[mObjectCount-mPublicKeyCount];
		}
		if(mExternalKeyCount > 0)
		{
			ResourceKey mExternalReferences[mExternalKeyCount];
		}
		if(mDelayLoadKeyCount > 0)
		{
			ResourceKey mDelayLoadReferences[mDelayLoadKeyCount];
		}
		if(mObjectCount > 0)
		{
			ObjectData mObjectData[mObjectCount];
		}
	} ContextData;

	ContextData mContextData;

	//
	//
	//

	typedef struct
	{
		float x,y,z;
	} Vector3;

	typedef struct
	{
		float x,y;
	} Vector2;

	char sig[4];
	if(sig != "WMAP" )
	{
		Warning("Invalid Signature. %s", sig);
		return -1;
	}

	uint32 version;
	if(version != 2)
	{
		Warning("Unknown version of detected.");
		return -1;
	}


	float   FOV;
	float   aspectRatio;
	Vector3 cameraPosition;
	Vector3 cameraDirection;


	typedef struct
	{
		Vector3 position;
		float   rotY;
		Vector2 size;
		uint32  worldId <format=hex>; // Hash of the world name
		uint32  lotId;

	} LotInfo <read=ReadLotInfo>;

	string ReadLotInfo(LotInfo& lotInfo)
	{
		string s;
		SPrintf(s, "[ID %-16u][World 0x%08x]", lotInfo.lotId, lotInfo.worldId);
		return s;
	}


	uint32  lotCount;
	if (lotCount>0)
	{
		LotInfo lots[lotCount];
	}
