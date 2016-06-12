# Prérequis
Le projet GeneTipe possède une dépendance vers Yojson. Pensez à l'installer avant de compiler sinon le build renverra une erreur. De plus ocamlfind et ocamlbuild sont tous les deux nécessaire pour compiler. 

# Build et utilisation de GeneTipe
Pour compiler le projet, rien de plus simple si les prérequis sont remplis. Il suffit de lancer `$ make`. Notez qu'ainsi deux programmes et la documentation sont automatiquement générés.

Les programmes sont genpts et genetipe. Pour apprendre comment les utiliser exécutez `./genpts --help` ou `./genetipe --help`.
Une utilisation typique consistera à combiner les deux via un pipe (|) :
`$ ./genpts "(x*x)+2" | ./genetipe params.json`

# Comment tester dans un interpréteur toplevel

Comme il arrive toujours qu'il y ait des bugs dans la première version d'un programme, il faut tester ce qu'on fait pour qu'au minimum le code compile ^^. Pour cela exécuter une fonction dans l'interpréteur peut être pratique.

Par contre pour bien le faire c'est pas aussi simple que ça peut en avoir l'air.
Juste recopier les .ml dans un éditeur toplevel ne marche pas parce qu'on ne vérifie pas si les .mli correspondent bien par exemple.
Du coup voici la marche à suivre pour tester le code :

1. Dans le dossier du projet exécuter `$ make cma`

2. Exécuter `$ ocaml` dans le dossier GeneTipe (IMPORTANT!) pour lancer un interpréteur toplevel OCaml avec les modules de GeneTipe chargés

3. Faire des tests en oubliant pas que les fonctions dans le module A s'appellent `A.le_nom_de_la_fonction`

Pour ajouter un module à GeneTipe il suffit de l'ajouter dans la liste GeneTipe.mllib

Notez que pour débugguer une autre bonne idée peut être d'utiliser ocamldebug. Pour cela on compile les programmes avec `$ make debug` et on lance `$ ocamldebug genetipe.debug [arguments]`

# Générer la documentation

Pour fabriquer automatiquement la documentation de nos modules à partir des commentaires en `(** *)`, il suffit de lancer la commande `$ make doc`

Pour en savoir plus sur la syntaxe des commentaires de documentation lire : http://caml.inria.fr/pub/docs/manual-ocaml/ocamldoc.html#sec334