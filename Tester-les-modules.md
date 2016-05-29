# Comment tester le code ?
Comme il arrive toujours qu'il y ait des bugs dans la première version d'un programme, il faut tester ce qu'on fait pour qu'au minimum le code compile ^^

Par contre pour bien le faire c'est pas aussi simple que ça peut en avoir l'air.
Juste recopier les .ml dans un éditeur toplevel ne marche pas parceque on ne vérifie pas si les .mli correspondent bien par exemple.
Du coup voici la marche à suivre pour tester le code :
1. Dans le dossier du projet exécuter `$ ocamlbuild A.cma` où A est le nom du module à tester
(Noter que l'extension cma oblige OCaml à inclure aussi les dépendances)
2. `$ ocaml -I _build A.cma` pour lancer un interpréteur toplevel OCaml avec le module A chargé
3. Faire des tests en oubliant pas que les fonctions dans le module A s'appelle `A.le_nom_de_la_fonction`

Si vous avez besoin de tester plusieurs modules indépendants à la fois il suffit de les mettre à la suite
`A.cma` -> `A.cma B.cma C.cma`