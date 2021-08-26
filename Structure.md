Cette page porte sur des réflexions diverses sur le contenu, la structure et l'articulation du programme de MPI (et peut-être, dans une moindre mesure, des autres programmes)

# Informatiques exacte et approchée

Une dimension intéressante du programme de MPI est la distinction entre informatique exacte et informatique approchée&nbsp;: d'un côté ce que l'on peut faire exactement avec ordinateur, et de l'autre ce que l'on ne peut pas faire, ou que l'on peut faire efficacement (ou même ce que l'on ne sait pas faire efficacement sans avoir montré que c'est impossible).

Dans la première catégorie, on peut mettre (dans une certaine mesure) la classe&nbsp;**P** de décidabilité, pour les problèmes de décision. Beaucoup d'algorithmes classiques entrent aussi dans cette catégorie. On peut trier efficacement un tableau, on peut efficacement effectuer un tri topologique etc. Niveau décidabilité efficace, des choses très simples comme déterminer si une liste est triée, ou plus intéressantes comme décider si deux expressions rationnelles dénotent le même langage. Dans les programmes, les algorithmes sur les textes et sur les graphes entrent dans cette catégorie.

Ce que l'on peut faire exactement, mais pas forcément efficacement nous fait facilement aller vers la classe **NP**. On a SAT, bien sûr. Mais pas seulement. On peut citer la primalité d'un entier, qui est dans **P** mais en pratique, reste délicat à utiliser.

Dans la seconde catégorie, l'informatique inexacte, on trouve ce que, de toutes façons, on... heuristiques, voyageur de commerce, algorithmes probabilistes.