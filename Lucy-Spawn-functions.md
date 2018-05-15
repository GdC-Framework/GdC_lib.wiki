## GDC_fnc_lucySpawnGroupInf

Exemple
```cpp
inf_group1 = [getMarkerPos "mkr_group_inf", UNIT_SIDE, ["CUP_O_TK_INS_Commander", "CUP_O_TK_INS_Commander"]] call GDC_fnc_lucySpawnGroupInf;
```

```cpp
	Description:
	Spawn an infantery group

	Parameter(s):
		0 : ARRAY - position where to spawn the group
        1 : STRING - units side
        2 : ARRAY - Array of string classname of soldiers (First unit is group leader)
        3 (optional): NUMBER - Units skill level between 0 and 1 - If not set, no level is set (use the default level)

	Returns:
	the new group created
```

## GDC_fnc_lucySpawnGroupVehicle

```cpp
veh_group = [
	getMarkerPos "mkr_group_vehicle", UNIT_SIDE, 
	["rhs_btr80_msv"], 
	["rhs_msv_armoredcrew"],
	[["rhs_msv_armoredcrew"]],
	[["rhs_msv_rifleman", "rhs_msv_rifleman"]],
	true,
	0,
	15.0,
	["NONE", 0, 0]
] call GDC_fnc_lucySpawnGroupVehicle;
```

```cpp
	Description:
	Spawn a reinforcement group with a vehicle to drop them

	Parameter(s):
		0 : ARRAY - Spawn position
        1 : STRING - Group Side (WEST, EAST, INDEPENDENT, CIVILIAN)
        2 : ARRAY - Array of type of vehicles (Vehicles will spawn empty)
        3 : ARRAY - Array of infantry drivers (they will be forced to go to driver positions)
        4 (optional): ARRAY - Array of arrays of infantry gunners (they will be forced to go to gunners positions) - Format [["SOLDIER"], ["SOLDIER", SOLDIER"], []]
        5 (optional): ARRAY - Array of arrays of infantry soldiers (in case of multiple vehicles, you can set multiple arrays like gunners)
        6 (optional): BOOLEAN - Force soldiers to go in cargo of vehicles (true : go in cargo, false : nothing - Extra soldiers will spawn next to the vehicle) - Default is True
        7 (optional): NUMBER - Vehicles direction (Azimuth 0 - 360) - Default is 0
        8 (optional): NUMBER - Space between each vehicle spawned - Default is 20 meters.
        9 (optional): ARRAY - Array flying parameters [Special(NONE, FLY, FORM), Altitude(m) , Speed (m/s)] - Default is ["NONE", 0, 0] - Use them only for aerial vehicles
        10 (optional): NUMBER - Units skill level between 0 and 1 - If not set, no level is set (use the default level)

	Returns:
	An array which contains: [New group created, list of all group vehicles]
```

## GDC_fnc_lucySpawnStaticInf

```cpp
["CUP_O_TK_INS_Commander", [[22956.5,18882.3,8.84036,33.027],[22965,18876.1,8.83073,33.027],[22959.9,18873.4,5.32645,199.545]], EAST] call GDC_fnc_lucySpawnStaticInf;
```

Pour avoir les positions, posé vos unités dans l'éditeur. Sélectionnez plusieurs unités et lancer le script suivant dans la console de debug de l'éditeur. Vous n'aurez plus qu'à copier les positions qui seront mis dans votre presse papier directement.
```cpp
_PosDirArray = [];
    { 
    _veh = _x; 
    _pos_dir = [(getPosASL  _veh select 0), (getPosASL _veh select 1), getPosASL _veh select 2, getDir _veh]; 
    _PosDirArray = [_pos_dir] + _PosDirArray;
    } foreach (get3DENSelected "object"); 
    copyToClipboard str _PosDirArray;
```



```cpp
	Description:
	Spawn a static infantery
    Use the following command to get ASL position and azimuth in the debug console. Then, paste to your script and change unit type and side.
    _PosDirArray = [];
    { 
    _veh = _x; 
    _pos_dir = [(getPosASL  _veh select 0), (getPosASL _veh select 1), getPosASL _veh select 2, getDir _veh]; 
    _PosDirArray = [_pos_dir] + _PosDirArray;
    } foreach (get3DENSelected "object"); 
    copyToClipboard str _PosDirArray;
    
    # Old version...
    copyToClipboard format["static_unit_x = [SOLDAT, [[%1, %2, %3]], [%4], UNIT_SIDE] call GDC_fnc_lucySpawnStaticInf;", (getPosASL  player select 0), getPosASL player select 1, getPosASL player select 2, getDir player];

	Parameter(s):
		0 : STRING - unit class name
        1 : ARRAY - Array of units positions + azimuths
        2 : STRING - unit side (WEST, EAST, INDEPENDENT, CIVILIAN)
        3 (optional): STRING - Unit specific position - Values : DOWN, MIDDLE, UP, AUTO - Default is UP
        4 (optional): ARRAY - Unit disableAI utility, array of values: Values : TARGET, AUTOTARGET, MOVE, ANIM, FSM, AIMINGERROR, SUPPRESSION - Default is ["NOTHING"]
        5 (optional): NUMBER - Unit skill level between 0 and 1 - If not set, no level is set (use the default level)

	Returns:
	nothing
```

## GDC_fnc_lucySpawnVehicleReinforcement

```cpp
    heli_1 = [["RHS_Mi8mt_vvs", "rhs_msv_armoredcrew", ["rhs_msv_armoredcrew"], ["FLY", 50.0, 0]],
        ["rhs_msv_sergeant", "rhs_msv_rifleman", "rhs_msv_machinegunner", "rhs_msv_rifleman", "rhs_msv_medic"],
        UNIT_SIDE,
        180.0,
        getMarkerPos "mkr_spawn_heli", [getMarkerPos "mkr_landing"], [getMarkerPos "mkr_kill_heli"],  
        [getMarkerPos "mkr_move", getMarkerPos "mkr_move_2"],
        ["FULL", "CARELESS", "GREEN"],
        ["FULL", "AWARE", "RED", call GDC_fnc_lucyGetRandomFormation, "SAD"],
        True
    ] call GDC_fnc_lucySpawnVehicleReinforcement;
```

```cpp
	Description:
	Spawn a reinforcement group with a vehicle to drop them

	Parameter(s):
		0 : ARRAY - Array of vehicle parameters [Vehicle type, Pilot, [Crew], [Fly parameters (optional - default is ["NONE", 0, 0] - Example : ["B_Heli_Transport_01_F", "B_helicrew_F", ["B_helicrew_F", "B_helicrew_F"], ["NONE", 0, 0]]
        1 : ARRAY - Array of infantry group landed
        2 : STRING - Group Side (WEST, EAST, INDEPENDENT, CIVILIAN)
        3 : NUMBER - Spawn vehicle azimuth
        4 : ARRAY - Spawn position
        5 : ARRAY - Array of positions to go to landing position - Last position is landing position
        6 : ARRAY - Array of position to go out of the area
        7 (optional): ARRAY - Array of waypoints positions of landed group - Default is nothing
        8 (optional): ARRAY - Array for vehicle waypoints behaviour [speed, behaviour, combat mode] - Default is ["FULL", "CARELESS", "GREEN"]
        9 (optional): ARRAY - Array for landed group behaviour [speed, behaviour, combat mode, formation, waypoint type] - Default is ["FULL", "AWARE", "RED", "RANDOM", "SAD"]
        10 (optional): BOOLEAN - Enable/Disable delete of vehicle after action - it must be more than 3km of each player - Default is True
        11 (optional): NUMBER - Units skill level between 0 and 1 - If not set, no level is set (use the default level)

	Returns:
	An array which contains: [Vehicle group, vehicle object, Infantry landed group]
```
