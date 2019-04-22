Gaia est été écrit par Spirit en bonne partie pour MCC retrouver son github par ici => https://github.com/shaygman/mcc_sandbox.Altis/tree/master/gaia

Gaia permet de micro gérer les différentes unités IA en leur donnant des ordres, que ce soit patrouiller, attaquer, ...
Les IAs pourront utiliser les véhicules pour se déplacer

Si vous n'avez pas besoin de configuration spécifique, il suffit d'écrire dans votre **init.sqf** :

`[] call GDC_gaia_fnc_init;`

Dans le cas contraire, n'hésitez pas à regarder le code [fn_internalInit.sqf](https://github.com/GdC-Framework/GdC_lib/blob/master/gdc_lib_main/functions/gdc_gaia/fn_internalInit.sqf) pour avoir la liste des paramètres et leur ordre, si vous n'avez besoin que du 3ème paramètre, vous pouvez écrire `[nil, nil, PARAM3] call GDC_gaia_fnc_init`

Une petite aide vous permet de cacher les marqueurs préfixé par `"gaia_***"`. Copier ce code dans le `initplayerlocal.sqf`

`[] call GDC_Gaia_fnc_hideGaiaMarker;`


## Donner des ordres

`(group this) setVariable ["GAIA_ZONE_INTEND",["mkr_zone_1", "MOVE"]];`

Cette ligne est à mettre dans l'init d'une unité. Elle vise tout le groupe, demandant à Gaia de simplement patrouiller dans la zone.

`(group this)` peut être remplacer par simplement `this` si on est dans l'init du groupe.

`"GAIA_ZONE_INTEND"` est le nom de la variable qui est utilisé pour demander à gaia d'exécuter un ordre.

`"mkr_zone_1"` est la zone dans laquelle le groupe devra se déplacer.

`"MOVE"` est l'ordre donné au groupe, ici se déplacer simplement.

### Alternative
Une alternative existe pour simplifier l'écriture, depuis le groupe ou depuis du code
`["_group", "_zone", "_intend"] call GDC_Gaia_fnc_controlGroup`

* _group: le groupe concerné (rappel `group this` pour récupérer le group de l'unité)
* _zone: La zone concerné par l'ordre
* _intent: L'ordre à donner aux unités

A noter que cette méthode ne permet de ne donner qu'un seul ordre, et supprimera tout les précédents.

## Ordres disponibles
Les valeurs pouvant être dans la variable `"GAIA_zone_intend"` :

* MOVE
* NOFOLLOW
* FORTIFY

Chaque comportement souhaité a des effets sensiblement différent selon le groupe concerné, s'ils ont un mortiers, un véhicule terrestre ou encore un hélicoptère.


## Ordres internes
Les valeurs pouvant être dans la variable `"GAIA_Order"` :
Ce sont plutôt des variables internes, mais selon le comportement demandé, voici les différentes actions que Gaia sélectionnera selon les cas

* DoFortify
* DoClear
* DoPatrol
* DoRecon
* DoAttack
* DoHide
* DoMortar
* DoArtillery
* DoTransport
* DoCAS
* DoSupport
* DoGuard
* DoPark
* DoWait
