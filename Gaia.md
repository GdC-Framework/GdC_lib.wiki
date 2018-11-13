Gaia est été écrit par Spirit en bonne partie pour MCC retrouver son github par ici => https://github.com/shaygman/mcc_sandbox.Altis/tree/master/gaia

Gaia permet de micro gérer les différentes unités IA en leur donnant des ordres, que ce soit patrouiller, attaquer, ...
Les IAs pourront utiliser les véhicules pour se déplacer

Si vous n'avez pas besoin de configuration spécifique, il suffit d'écrire dans votre **init.sqf** :
`
// Init gaia
[] call GDC_gaia_fnc_init;
`

Dans le cas contraire, n'hésitez pas à regarder le code https://github.com/GdC-Framework/GdC_lib/blob/master/gdc_lib_main/functions/gdc_gaia/fn_init.sqf pour avoir la liste des paramètres et leur ordre, si vous n'avez besoin que du 3ème paramètre, vous pouvez écrire _[nil, nil, PARAM3] call GDC_gaia_fnc_init_