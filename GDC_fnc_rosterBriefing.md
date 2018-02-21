# Présentation
**GDC_fnc_rosterBriefing** est une fonction qui permet aux joueurs d'accéder à la composition des équipes pendant la phase de briefing.  
# Function Header
	Author: Skippy, Sparfell

	Description:
	Adds a "roster" tab in the diary displaying teams' composition.
	
	Parameter(s):
		0 (Optional): BOOL - AI are included (default: false)
		1 (Optional): BOOL - rank inclued (default: true)
		2 (Optional): BOOL - role inclued (default: true)

	Returns:
	nothing
# Utilisation
A lancer depuis le initPlayerLocal.sqf  
Tous les paramètres sont optionnels.
### Paramètres
0. _(optionnel)_ **BOOL** - Les IA qui sont dans le camp des joueurs sont inclues dans le roster. (default: false)
1. _(optionnel)_ **BOOL** - Affichage du grade. (default: true)
2. _(optionnel)_ **BOOL** - Affichage du rôle. (default: true)
### Exemples
La fonction avec les paramètres optionnels par défaut donne ça :  
`[false,true,true] call GDC_fnc_rosterBriefing;`  
Ce qui revient donc à écrire ça :  
`[] call GDC_fnc_rosterBriefing;`