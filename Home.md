* [CA_Init](home.md#ca_init)
* [CA_RemoveBuilding](home.md#ca_removebuilding)
* [CA_RayCastLine](home.md#ca_raycastline)
* [CA_RayCastLineID](home.md#ca_raycastlineid)
* [CA_RayCastLineExtraID](home.md#ca_raycastlineextraid)
* [CA_RayCastMultiLine](home.md#ca_raycastmultiline)
* [CA_RayCastLineAngle](home.md#ca_raycastlineangle)
* [CA_RayCastReflectionVector](home.md#ca_raycastreflectionvector)
* [CA_RayCastLineNormal](home.md#ca_raycastlinenormal)
* [CA_ContactTest](home.md#ca_contacttest)
* [CA_EulerToQuat](home.md#ca_eulertoquat)
* [CA_QuatToEuler](home.md#ca_quattoeuler)
* [CA_GetModelBoundingSphere](home.md#ca_getmodelboundingsphere)
* [CA_GetModelBoundingBox](home.md#ca_getmodelboundingbox)
* [CA_SetObjectExtraID](home.md#ca_setobjectextraid)
* [CA_GetObjectExtraID](home.md#ca_getobjectextraid)
* [CA_RayCastLineEx](home.md#ca_raycastlineex)
* [CA_RayCastLineAngleEx](home.md#ca_raycastlineangleex)
* [CA_CreateObject](home.md#ca_createobject)
* [CA_DestroyObject](home.md#ca_destroyobject)
* [CA_SetObjectPos](home.md#ca_setobjectpos)
* [CA_SetObjectRot](home.md#ca_setobjectrot)
* [CA_CreateObject_DC](home.md#ca_createobject_dc)
* [CA_DestroyObject_DC](home.md#ca_destroyobject_dc)
* [CA_SetObjectPos_DC](home.md#ca_setobjectpos_dc)
* [CA_SetObjectRot_DC](home.md#ca_setobjectrot_dc)
* [CA_DestroyAllObjects_DC](home.md#ca_destroyallobjects_dc)
* [CA_FindZ_For2DCoord](home.md#ca_findz_for2dcoord)
* [CA_IsPlayerOnSurface](home.md#ca_isplayeronsurface)
* [CA_RemoveBarriers](home.md#ca_removebarriers)
* [CA_RemoveBreakableBuildings](home.md#ca_removebreakablebuildings)
* [CA_IsPlayerInWater](home.md#ca_isplayerinwater)
* [CA_IsPlayerNearWater](home.md#ca_isplayernearwater)
* [CA_IsPlayerFacingWater](home.md#ca_isplayerfacingwater)
* [CA_IsPlayerBlocked](home.md#ca_isplayerblocked)
* [CA_GetRoomHeight](home.md#ca_getroomheight)
* [CA_GetRoomCenter](home.md#ca_getroomcenter)

----------------------------

#### CA_Init
>* **Returns:**
>	* 0 when there is no data loaded (ex. when you don't have the data file)
>	* 1 when loaded map successfully or was already loaded
 
***

#### CA_RemoveBuilding
>* **Parameters:**
>	* `modelid`: modelid_INFO
>	* `Float:x, Float:y, Float:z`: Float:x, Float:y, Float:z_INFO
>	* `Float:radius`: Float:radius_INFO
>* **Returns:**
>	* 0 when the map is already initialized
>	* 1 when successfully removed
>* **Remarks:**
>	You must use this function before using `CA_Init`
 
***

#### CA_RayCastLine
>* **Parameters:**
>	* `Float:StartX, Float:StartY, Float:StartZ`: Float:StartX, Float:StartY, Float:StartZ_INFO
>	* `Float:EndX, Float:EndY, Float:EndZ`: Float:EndX, Float:EndY, Float:EndZ_INFO
>	* `&Float:x, &Float:y, &Float:z`: &Float:x, &Float:y, &Float:z_INFO
>* **Returns:**
>	* 0 if the ray didn't collide with anything
>	* WATER_OBJECT if the ray collided with water
>	* The model of the object the ray collided
 
***

#### CA_RayCastLineID
>* **Parameters:**
>	* `Float:StartX, Float:StartY, Float:StartZ`: Float:StartX, Float:StartY, Float:StartZ_INFO
>	* `Float:EndX, Float:EndY, Float:EndZ`: Float:EndX, Float:EndY, Float:EndZ_INFO
>	* `&Float:x, &Float:y, &Float:z`: &Float:x, &Float:y, &Float:z_INFO
>* **Returns:**
>	* -1 if the ray collided with a static object or water
>	* 0 if the ray didn't collide with anything
>	* The index of the object the ray collided
>* **Remarks:**
>	This only works with objects created with `add` enabled in `CA_CreateObject`, such as the objects created by the "_DC" functions
 
***

#### CA_RayCastLineExtraID
>* **Parameters:**
>	* `type`: type_INFO
>	* `Float:StartX, Float:StartY, Float:StartZ`: Float:StartX, Float:StartY, Float:StartZ_INFO
>	* `Float:EndX, Float:EndY, Float:EndZ`: Float:EndX, Float:EndY, Float:EndZ_INFO
>	* `&Float:x, &Float:y, &Float:z`: &Float:x, &Float:y, &Float:z_INFO
>* **Returns:**
>	* -1 if the ray collided with a static object or water
>	* -1 if the extra ID is unmodified
>	* 0 if the ray didn't collide with anything
>	* The index of the object the ray collided
>* **Remarks:**
>	This only works with objects created with `add` enabled in `CA_CreateObject`, such as the objects created by the "_DC" functions
 
***

#### CA_RayCastMultiLine
>* **Parameters:**
>	* `Float:StartX, Float:StartY, Float:StartZ`: Float:StartX, Float:StartY, Float:StartZ_INFO
>	* `Float:EndX, Float:EndY, Float:EndZ`: Float:EndX, Float:EndY, Float:EndZ_INFO
>	* `Float:retx[], Float:rety[], Float:retz[]`: Float:retx[], Float:rety[], Float:retz[]_INFO
>	* `Float:retdist[]`: Float:retdist[]_INFO
>	* `ModelIDs[]`: ModelIDs[]_INFO
>	* `size = sizeof(retx)`: size = sizeof(retx)_INFO
>* **Returns:**
>	* -1 if the ray collided with more points than than permitted by the `size` parameter
>	* 0 if the ray didn't collide with anything
>	* The number of points collided
 
***

#### CA_RayCastLineAngle
>* **Parameters:**
>	* `Float:StartX, Float:StartY, Float:StartZ`: Float:StartX, Float:StartY, Float:StartZ_INFO
>	* `Float:EndX, Float:EndY, Float:EndZ`: Float:EndX, Float:EndY, Float:EndZ_INFO
>	* `&Float:x, &Float:y, &Float:z`: &Float:x, &Float:y, &Float:z_INFO
>	* `&Float:rx, &Float:ry, &Float:rz`: &Float:rx, &Float:ry, &Float:rz_INFO
>* **Returns:**
>	* 0 if the ray didn't collide with anything
>	* WATER_OBJECT if the ray collided with water
>	* The model of the object the ray collided
 
***

#### CA_RayCastReflectionVector
>* **Parameters:**
>	* `Float:StartX, Float:StartY, Float:StartZ`: Float:StartX, Float:StartY, Float:StartZ_INFO
>	* `Float:EndX, Float:EndY, Float:EndZ`: Float:EndX, Float:EndY, Float:EndZ_INFO
>	* `&Float:x, &Float:y, &Float:z`: &Float:x, &Float:y, &Float:z_INFO
>	* `&Float:nx, &Float:ny, &Float:nz`: &Float:nx, &Float:ny, &Float:nz_INFO
>* **Returns:**
>	* 0 if the ray didn't collide with anything
>	* WATER_OBJECT if the ray collided with water
>	* The model of the object the ray collided
 
***

#### CA_RayCastLineNormal
>* **Parameters:**
>	* `Float:StartX, Float:StartY, Float:StartZ`: Float:StartX, Float:StartY, Float:StartZ_INFO
>	* `Float:EndX, Float:EndY, Float:EndZ`: Float:EndX, Float:EndY, Float:EndZ_INFO
>	* `&Float:x, &Float:y, &Float:z`: &Float:x, &Float:y, &Float:z_INFO
>	* `&Float:nx, &Float:ny, &Float:nz`: &Float:nx, &Float:ny, &Float:nz_INFO
>* **Returns:**
>	* 0 if the ray didn't collide with anything
>	* WATER_OBJECT if the ray collided with water
>	* The model of the object the ray collided
 
***

#### CA_ContactTest
>* **Parameters:**
>	* `modelid`: modelid_INFO
>	* `Float:x, Float:y, Float:z`: Float:x, Float:y, Float:z_INFO
>	* `Float:rx, Float:ry, Float:rz`: Float:rx, Float:ry, Float:rz_INFO
>* **Returns:**
>	* 0 if the object model doesn't collide with the world with the specified
>	* 1 otherwise
 
***

#### CA_EulerToQuat
>* **Parameters:**
>	* `Float:rx, Float:ry, Float:rz`: Float:rx, Float:ry, Float:rz_INFO
>	* `&Float:x, &Float:y, &Float:z, &Float:w`: &Float:x, &Float:y, &Float:z, &Float:w_INFO
>* **Returns:**
>	* Always 1
 
***

#### CA_QuatToEuler
>* **Parameters:**
>	* `&Float:x, &Float:y, &Float:z, &Float:w`: &Float:x, &Float:y, &Float:z, &Float:w_INFO
>	* `Float:rx, Float:ry, Float:rz`: Float:rx, Float:ry, Float:rz_INFO
>* **Returns:**
>	* Always 1
 
***

#### CA_GetModelBoundingSphere
>* **Parameters:**
>	* `modelid`: modelid_INFO
>	* `&Float:offx, &Float:offy, &Float:offz`: &Float:offx, &Float:offy, &Float:offz_INFO
>	* `&Float:radius`: &Float:radius_INFO
>* **Returns:**
>	* 0 if the model is invalid
>	* 1 otherwise
 
***

#### CA_GetModelBoundingBox
>* **Parameters:**
>	* `modelid`: modelid_INFO
>	* `&Float:minx, &Float:miny, &Float:minz`: &Float:minx, &Float:miny, &Float:minz_INFO
>	* `&Float:maxx, &Float:maxy, &Float:maxz`: &Float:maxx, &Float:maxy, &Float:maxz_INFO
>* **Returns:**
>	* 0 if the model is invalid
>	* 1 otherwise
 
***

#### CA_SetObjectExtraID
>* **Parameters:**
>	* `index`: index_INFO
>	* `type`: type_INFO
>	* `data`: data_INFO
>* **Returns:**
>	* Always 1 (which needs to be changed to be like CA_GetObjectExtraID's returns...)
 
***

#### CA_GetObjectExtraID
>* **Parameters:**
>	* `index`: index_INFO
>	* `type`: type_INFO
>* **Returns:**
>	* -1 if the index or type is invalid
>	* The data stored in the extra ID
 
***

#### CA_RayCastLineEx
>* **Parameters:**
>	* `Float:StartX, Float:StartY, Float:StartZ`: Float:StartX, Float:StartY, Float:StartZ_INFO
>	* `Float:EndX, Float:EndY, Float:EndZ`: Float:EndX, Float:EndY, Float:EndZ_INFO
>	* `&Float:x, &Float:y, &Float:z`: &Float:x, &Float:y, &Float:z_INFO
>	* `&Float:rx, &Float:ry, &Float:rz, &Float:rw`: &Float:rx, &Float:ry, &Float:rz, &Float:rw_INFO
>	* `&Float:cx, &Float:cy, &Float:cz`: &Float:cx, &Float:cy, &Float:cz_INFO
>* **Returns:**
>	* 0 if the ray didn't collide with anything
>	* WATER_OBJECT if the ray collided with water
>	* The model of the object the ray collided
 
***

#### CA_RayCastLineAngleEx
>* **Parameters:**
>	* `Float:StartX, Float:StartY, Float:StartZ`: Float:StartX, Float:StartY, Float:StartZ_INFO
>	* `Float:EndX, Float:EndY, Float:EndZ`: Float:EndX, Float:EndY, Float:EndZ_INFO
>	* `&Float:x, &Float:y, &Float:z`: &Float:x, &Float:y, &Float:z_INFO
>	* `&Float:rx, &Float:ry, &Float:rz`: &Float:rx, &Float:ry, &Float:rz_INFO
>	* `&Float:ocx, &Float:ocy, &Float:ocz`: &Float:ocx, &Float:ocy, &Float:ocz_INFO
>	* `&Float:orx, &Float:ory, &Float:orz`: &Float:orx, &Float:ory, &Float:orz_INFO
>* **Returns:**
>	* 0 if the ray didn't collide with anything
>	* WATER_OBJECT if the ray collided with water
>	* The model of the object the ray collided
 
***

#### CA_CreateObject
>* **Parameters:**
>	* `modelid`: modelid_INFO
>	* `Float:x, Float:y, Float:z`: Float:x, Float:y, Float:z_INFO
>	* `Float:rx, Float:ry, Float:rz`: Float:rx, Float:ry, Float:rz_INFO
>	* `bool:add = false`: bool:add = false_INFO
>* **Returns:**
>	* -1 if the specified model has no collision (should be changed to -2, to avoid confusion with unmanaged objects)
>	* -1 if `add` is false
>	* The index of the created collision object
>* **Remarks:**
>	ONLY CREATES THE COLLISION, NOT THE IN-GAME OBJECT
 
***

#### CA_DestroyObject
>* **Parameters:**
>	* `index`: index_INFO
>* **Returns:**
>	* -1 if the specified model has no collision (should be changed to -2, to avoid confusion with unmanaged objects)
>	* -1 if `add` is false
>	* The index of the created collision object
 
***

#### CA_SetObjectPos
>* **Parameters:**
>	* `index`: index_INFO
>	* `Float:x, Float:y, Float:z`: Float:x, Float:y, Float:z_INFO
>* **Returns:**
>	* 0 if the object doesn't exist
>	* 1 if the new position was set successfully
 
***

#### CA_SetObjectRot
>* **Parameters:**
>	* `index`: index_INFO
>	* `Float:rx, Float:ry, Float:rz`: Float:rx, Float:ry, Float:rz_INFO
>* **Returns:**
>	* 0 if the object doesn't exist
>	* 1 if the new rotation was set successfully
 
***

#### CA_CreateObject_DC
>* **Parameters:**
>	* `modelid`: modelid_INFO
>	* `Float:x, Float:y, Float:z`: Float:x, Float:y, Float:z_INFO
>	* `Float:rx, Float:ry, Float:rz`: Float:rx, Float:ry, Float:rz_INFO
>	* `Float:drawdistance = 300.0`: Float:drawdistance = 300.0_INFO
>* **Returns:**
>	* -1 if the object couldn't be created
>	* -1 if there are too many "DC" objects
>	* The "DC" index of the created object
>* **Remarks:**
>	The index returned by this function can only be used by "DC" functions
 
***

#### CA_DestroyObject_DC
>* **Parameters:**
>	* `index`: index_INFO
>* **Returns:**
>	* -1 if the index is invalid
>	* -1 if the object doesn't exist
>	* 1 or next interator index if the object was destroyed
 
***

#### CA_SetObjectPos_DC
>* **Parameters:**
>	* `index`: index_INFO
>	* `Float:x, Float:y, Float:z`: Float:x, Float:y, Float:z_INFO
>* **Returns:**
>	* -1 if the index is invalid
>	* -1 if the object doesn't exist
>	* 1 if the new position was set successfully
 
***

#### CA_SetObjectRot_DC
>* **Parameters:**
>	* `index`: index_INFO
>	* `Float:rx, Float:ry, Float:rz`: Float:rx, Float:ry, Float:rz_INFO
>* **Returns:**
>	* -1 if the index is invalid
>	* -1 if the object doesn't exist
>	* 1 if the new rotation was set successfully
 
***

#### CA_DestroyAllObjects_DC
>* **Returns:**

>* **Remarks:**
>	Destroys all DC objects
 
***

#### CA_FindZ_For2DCoord
>* **Returns:**

>* **Remarks:**
>	The ColAndreas alternative for MapAndreas's entire function
>	This function does everything MapAndreas is capable of doing, and without the ground limit
 
***

#### CA_IsPlayerOnSurface
>* **Parameters:**
>	* `playerid`: playerid_INFO
>	* `Float:tolerance = 1.5`: Float:tolerance = 1.5_INFO
>* **Returns:**
>	* 0 if the player is not on the ground
>	* 1 if the player is on the ground
 
***

#### CA_RemoveBarriers
>* **Returns:**
>	* Always 1
>* **Remarks:**
>	Removes all of the barrier object collisions
>	You must use this function before using `CA_Init`
 
***

#### CA_RemoveBreakableBuildings
>* **Returns:**
>	* Always 1
>* **Remarks:**
>	Removes all of the breakable object collisions
>	You must use this function before using `CA_Init`
 
***

#### CA_IsPlayerInWater
>* **Parameters:**
>	* `playerid`: playerid_INFO
>	* `&Float:depth`: &Float:depth_INFO
>	* `&Float:playerdepth`: &Float:playerdepth_INFO
>* **Returns:**
>	* 0 if the player is not in water
>	* 1 if the player is in water
 
***

#### CA_IsPlayerNearWater
>* **Parameters:**
>	* `playerid`: playerid_INFO
>	* `Float:dist = 3.0`: Float:dist = 3.0_INFO
>	* `Float:height = 3.0`: Float:height = 3.0_INFO
>* **Returns:**
>	* 0 if the player is not in water
>	* 1 if the player is in water
>* **Remarks:**
>	Checks for water all around the player
 
***

#### CA_IsPlayerFacingWater
>* **Parameters:**
>	* `playerid`: playerid_INFO
>	* `Float:dist = 3.0`: Float:dist = 3.0_INFO
>	* `Float:height = 3.0`: Float:height = 3.0_INFO
>* **Returns:**
>	* 0 if the player is not in water
>	* 1 if the player is in water
>* **Remarks:**
>	Checks for water only in front of the player
 
***

#### CA_IsPlayerBlocked
>* **Parameters:**
>	* `playerid`: playerid_INFO
>	* `Float:dist = 1.5`: Float:dist = 1.5_INFO
>	* `Float:height = 0.5`: Float:height = 0.5_INFO
>* **Returns:**
>	* 0 if the player is not blocked
>	* 1 if the player is blocked
 
***

#### CA_GetRoomHeight
>* **Parameters:**
>	* `Float:x, Float:y, Float:z`: Float:x, Float:y, Float:z_INFO
>* **Returns:**
>	* 0.0 if there is either no floor or no ceiling
>	* The distance from the ceiling to the floor
 
***

#### CA_GetRoomCenter
>* **Parameters:**
>	* `Float:x, Float:y, Float:z`: Float:x, Float:y, Float:z_INFO
>	* `&Float:m_x, &Float:m_y`: &Float:m_x, &Float:m_y_INFO
>* **Returns:**
>	* -1.0 if there isn't enough collisions to determine the center
>	* The radius of the circle formed by the test
 
***

