# Comment tester le code

Comme il arrive toujours qu'il y ait des bugs dans la première version d'un programme, il faut tester ce qu'on fait pour qu'au minimum le code compile ^^

Par contre pour bien le faire c'est pas aussi simple que ça peut en avoir l'air.
Juste recopier les .ml dans un éditeur toplevel ne marche pas parce qu'on ne vérifie pas si les .mli correspondent bien par exemple.
Du coup voici la marche à suivre pour tester le code :

1. Dans le dossier du projet exécuter `$ ocamlbuild GeneTipe.cma`

2. Exécuter `$ ocaml` dans le dossier GeneTipe (IMPORTANT!) pour lancer un interpréteur toplevel OCaml avec les modules de GeneTipe chargés

3. Faire des tests en oubliant pas que les fonctions dans le module A s'appellent `A.le_nom_de_la_fonction`

Pour ajouter un module à GeneTipe il suffit de l'ajouter dans la liste GeneTipe.mllib

# Générer la documentation

Pour fabriquer automatiquement la documentation de nos modules à partir des commentaires en `(** *)`, il suffit de lancer la commande `$ ocamlbuild GeneTipe.docdir/index.html`

Pour en savoir plus sur la syntaxe des commentaires de documentation lire : http://caml.inria.fr/pub/docs/manual-ocaml/ocamldoc.html#sec334