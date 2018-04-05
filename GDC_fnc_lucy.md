# Présentation
**LUCY** est une librairie de fonctions permettent de faire spawn des IAs via scripts et de les mettre en mouvement. L'utilisation de ces fonctions pourra permettre une optimisation et une amélioration des performances grâce à l'utilisation du HC, ainsi qu'en limitant le nombre d'IA en simultané sur la carte (on ne spawn pas ce que les joueurs ne voient pas). Attention, ce n'est pas un module miracle qui va solutionner tous vos problèmes, notamment de performance ! Pour en tirer le meilleur, il faut réfléchir et comprendre ce que l'on scripte. Les avantages entraînent aussi quelques inconvénients : 

*Avantages* : 
* utilisation du HC simplifiée
* remplir une zone d'ennemis peut se faire très rapidement
* peut servir de base pour créer des scripts plus complexes (vagues de renforts, ...)
* réutilisation de scripts d'une mission à l'autre (car oui, quand on scripte, on est fainéant !)

*Inconvénients* : 
* ennemis non visibles directement sur Eden (vu qu'ils vont spawn en direct pendant la mission, vous devrez lancer la mission pour les voir)
* nécessite de faire pas mal de scripts et de comprendre comment ça fonctionne
* complexité de certaines fonctions (oui **GDC_fnc_lucySpawnVehicleReinforcement**, c'est toi qu'on regarde)

Chaque fonction est fournie avec une multitude de paramètres afin de coller au maximum à ce qu'il est possible de faire dans l'éditeur. Il est très vivement recommandé de s'inspirer très fortement des exemples de cette page : copié/collé de la fonction, puis modification des paramètres pour s'adapter à ce que vous souhaitez faire, notamment pour certaines fonctions que même le créateur de la librairie copie/colle d'une mission à l'autre. 

La librairie embarque aussi des fonctions qui ne seront pas documentées ici et qui sont utilisées dans la mécanique interne du système. Pour plus de précisions, n'hésitez pas à contacter les développeurs.

# Les base de LUCY
Afin d'utiliser Lucy, vous devez tout d'abord l'initialiser. Pour se faire, appelez la fonction **GDC_fnc_lucyInit** dans votre script init.sqf. La fonction peut prendre en paramètre des configurations spécifiques pour modifier le comportement des autres fonctions.

init.sqf : `[] call GDC_fnc_lucyInit;`

La deuxième fonction que vous allez utiliser est la fonction magique qui vous permettra d'exécuter du code sur le HC sans vous poser de question, depuis un script (init.sqf au hasard), depuis un trigger, depuis où vous voudrez : **GDC_fnc_lucyExecVMHC**. Elle permet d'exécuter un script sqf uniquement sur le HC. Le système est prévu pour que lorsque vous êtes dans l'éditeur, les scripts soient exécutés en local. Cela permet de se passer de HC pendant l'édition afin de faire des tests sur le mode Solo. Elle est pas belle la vie ?
Utilisation : 

`["mon_super_script.sqf"] call GDC_fnc_lucyExecVMHC`;

# Utilisation de LUCY
In progress...

# Documentation des fonctions
In progress...
