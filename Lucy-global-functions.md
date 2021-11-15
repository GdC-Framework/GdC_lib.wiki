## GDC_fnc_lucyInit

Initialise les fonctions de Lucy, les fonctions pourront provoquer des erreurs si celle-ci n'est pas appelée avant.

Exemple
```cpp
[] call GDC_fnc_lucyInit;
```

Paramètre | Type | Description | Valeur par défaut
---------- | ----------- | ------------------- | -------------
`Délais` | Number | Délais entre chaque spawn d'unité | 1.0
`Spawn static marqueur` | String | Nom du marqueur pour le spawn static d'unité | "mkr_spawn_static_unit" | Useless
`Clean les cadavres` | Bool | Active ou désactive la suppression des cadavres | True | (le clean est fait par arma maintenant)
`Timer pour cadavre` | Number | Temps en secondes, entre chaque vérification de suppression des cadavres | 600.0
`Clean épave` | Bool | Active ou désactive la suppression des véhicules détruits | False
`Timer pour épave` | Number | Temps en secondes, entre chaque vérification de suppression des épaves | 3600.0
`Désactive Fatigue IA` | Bool | Désactive ou active la fatigue des ias | True
`Clean inventaire véhicule ia` | Bool | Supprime l'inventaire des véhicules spawné par Lucy | True
`Rank du leader ia` | String | Définit le grade des chefs de groupe | "COLONEL"
`Suppression des groupes vides` | Bool | Les groupes crées via LUCY sont supprimés lorsque tous les membres sont morts | False

## GDC_fnc_lucyExecVMHC

Sécurise le lancement d'un script sur HC

Exemple
```cpp
["script.sqf"] call GDC_fnc_lucyExecVMHC;
```

Paramètre | Type | Description | Valeur par défaut
---------- | ----------- | ------------------- | -------------
`script` | String | Fichier ou commandes à exécuter | 

## GDC_fnc_lucyRemoteExecVMHC

Sécurise le lancement d'un script sur HC depuis n'importe quel contexte

Exemple
```cpp
["script.sqf"] call GDC_fnc_lucyRemoteExecVMHC;
```

Paramètre | Type | Description | Valeur par défaut
---------- | ----------- | ------------------- | -------------
`script` | String | Fichier ou commandes à exécuter | 

## GDC_fnc_lucyConfigLoadoutIA

Spécifie un script pour charger les loadouts des ia qui spawneront.
Le fichier recevra `[unit]`, libre à vous de ne rien faire ou d'écraser selon l'unité qui a été spawn

Exemple
```cpp
["ia_loadout.sqf"] call GDC_fnc_lucyConfigLoadoutIA;
```

`ia_loadout.sqf`
```cpp
loadoutUS_COMMANDANT = 
{
	_unit = _this select 0;

    removeAllWeapons _unit;
    removeAllItems _unit;
    removeAllAssignedItems _unit;
    removeUniform _unit;
    removeVest _unit;
    removeBackpack _unit;
    removeHeadgear _unit;
    removeGoggles _unit;

    _unit forceAddUniform "rhs_uniform_FROG01_d";
    _unit addItemToUniform "ACRE_PRC343";
    for "_i" from 1 to 4 do {_unit addItemToUniform "ACE_fieldDressing";};
    _unit addItemToUniform "ACE_EarPlugs";
    _unit addItemToUniform "ACE_tourniquet";
    _unit addItemToUniform "rhsusf_acc_eotech_552";
    for "_i" from 1 to 3 do {_unit addItemToUniform "11Rnd_45ACP_Mag";};
    _unit addVest "rhsusf_spc_rifleman";
    for "_i" from 1 to 2 do {_unit addItemToVest "ACE_CableTie";};
    for "_i" from 1 to 6 do {_unit addItemToVest "rhs_mag_30Rnd_556x45_Mk318_Stanag";};
    for "_i" from 1 to 3 do {_unit addItemToVest "SmokeShellPurple";};
    for "_i" from 1 to 4 do {_unit addItemToVest "rhs_mag_m67";};
    _unit addBackpack "rhsusf_assault_eagleaiii_coy";
    _unit addItemToBackpack "ACRE_PRC148";
    _unit addItemToBackpack "ACRE_PRC148";
    for "_i" from 1 to 8 do {_unit addItemToBackpack "rhs_mag_30Rnd_556x45_Mk318_Stanag";};
    _unit addHeadgear "H_Beret_Colonel";

    _unit addWeapon "rhs_weap_m4a1_carryhandle";
    _unit addPrimaryWeaponItem "optic_Hamr";
    _unit addWeapon "rhs_weap_M136";
    _unit addWeapon "hgun_Pistol_heavy_01_F";
    _unit addWeapon "ACE_VectorDay";

    _unit linkItem "ItemMap";
    _unit linkItem "ItemCompass";
    _unit linkItem "ItemWatch";

};


_unit = _this select 0;
_unit_classname = typeOf _unit;
switch _unit_classname do 
{
    case "CUP_O_TK_INS_Commander": {[_unit] call loadoutUS_COMMANDANT};
};
```


Paramètre | Type | Description | Valeur par défaut
---------- | ----------- | ------------------- | -------------
`fichier de loadout` | String | Nom du fichier à exécuter pour s'occuper du loadout | 
