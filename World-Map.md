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
|        7FF94306A2E13469        |   Willow Creek     | BG |
|        20DB0BCB8404FC80        |      Newcrest      | BG| 
|        AAC33A32114214F3        |    Oasis Springs   | BG|
|        03ED04BAF106C606        | Magnolia Promenade | EP01|
|        07512D800595E8CC        |     Windenburg     | EP02|
|        AE78789B0D1A46F3        |     San Myshuno    | EP03|
|        E8B255E3C0C7EA98        |   Brindleton Bay   | EP04|
|        7256EB011CA14C38        |   Del Sol Valley   | EP06|
|        7B3A01504C059FAF        |        Sulani      | EP07|
|        9FD75944B340DC85        |    Britechester    | EP08|
|        0DF5E4A8B535B09C        |  Evergreen Harbor  | EP09|
|        4EB88DA83089F71D        |    Mt. Komorebi    | EP10|
|        8539C1F23B07721C        |  Henford-on-Bagley | EP11|
|        B7A7C2B197D600F8        |     Copperdale     | EP12|
|        061976C6F782FA02        |     San Sequoia    | EP13|
|        B7A66FBE558B774E        |   Chestnut Ridge   | EP14|
|        319A170B886CD1B1        |       Tomarang     | EP15|
|        DC17E09DBE9546AA        |  Ciudad Enamorada  | EP16|
|        1DBE4A69286A227F        |     Ravenwood      | EP17|
|        17C165989A2D06A8        |       Nordhaven    | EP18|
|        3530D12CA47269DD        |     Innisgreen     | EP19|
|        5335905556F92DFD        |     Gibbi Point    | EP20|
|        7C13F3270574C1D1        |    Granite Falls   | GP01|
|        B09AF66F544596E1        |  Forgotten Hollow  | GP04|
|        C5D8D7BDB9E6369F        |    Selvadorada     | GP06|
|        5AD6900DB7E0D970        |    StrangerVille   | GP07|
|        02D4732DAA3BE782        |    Glimmerbrook    | GP08|
|        2A233B34B786B2A7        |        Batuu       | GP09|
|        E58C575D053FB61D        |      Tartosa       | GP11|
|        DE8EF4782431453E        |    Moonwood Mill   | GP12|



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
