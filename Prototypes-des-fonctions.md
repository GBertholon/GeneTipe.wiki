#Représentation mémoire
Le type dna représente un arbre d'évaluation d'une fonction, un noeud peut contenir au choix :
-> Une opération binaire `string*(float->float->float)*dna`
-> Une opération unaire `string*(float->float)*dna`
-> Une constante
-> Une variable

#Liste des fonctions

## Création de nouveaux individus
- create_random max_depth
- init_population

## Reproduction
- take_dna giver max_depth law
- crossover base giver max_depth law
- mutation base max_depth law
- reproduce

## Sélection
- eval dna x
- shuffle
- fitness dna
- tournament

## Autres
- evolve
- print_dna
