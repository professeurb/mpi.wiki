# Ce que dit le programme

* Notion de fils d’exécution. Non-déterminisme de l’exécution.
    * Les notions sont présentées au tableau en privilégiant le pseudo-code&nbsp;; elles sont mises en œuvre au cours de travaux pratiques en utilisant les bibliothèques POSIX `pthread` (en langage C) ou `Thread` (en langage OCaml), au choix du professeur, selon les modalités précisées en annexe. On s’en tient aux notions de base&nbsp;: création, attente de terminaison.
* Synchronisation de fils d’exécution. Algorithme de Peterson pour deux fils d’exécution. Algorithme de la boulangerie de Lamport pour plusieurs fils d’exécution.
    * On illustre l’importance de l’atomicité par quelques exemples et les dangers d’accès à une variable en l’absence de synchronisation. On présente les notions de mutex et sémaphores.

> Les concepts sont illustrés sur des schémas de synchronisation classiques&nbsp;: rendez-vous, producteur-consommateur. Les étudiants sont également sensibilisés au non-déterminisme et aux problèmes d’interblocage et d’équité d’accès, illustrables sur le problème classique du dîner des philosophes.

# Documentation

## Bibliothèques
### `pthread`
  * [Présentation détaillée à CMU](https://www.cs.cmu.edu/afs/cs/academic/class/15492-f07/www/pthreads.html)
### `Thread`
* [API](https://ocaml.org/api/Thread.html)
  
Dans `utop`, il faut
```ocaml
#thread ;;
#require "threads.posix" ;;
```

## Notions diverses

* [Algorithme de Peterson](https://fr.wikipedia.org/wiki/Algorithme_de_Peterson) ([en](https://en.wikipedia.org/wiki/Peterson%27s_algorithm))
* [Algorithme de la boulangerie](https://fr.wikipedia.org/wiki/Algorithme_de_la_boulangerie) ([en](https://en.wikipedia.org/wiki/Lamport%27s_bakery_algorithm)), [article original](http://lamport.azurewebsites.net/pubs/bakery.pdf)
* [Schéma producteur-consommateur](https://en.wikipedia.org/wiki/Producer–consumer_problem) (voir aussi le [Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-sema.pdf) et le [Little Book](https://greenteapress.com/wp/semaphores/))

## Développements possibles

* [Problème du consensus](https://fr.wikipedia.org/wiki/Problème_du_consensus) ([en](https://en.wikipedia.org/wiki/Consensus_(computer_science)))
* [Problème des généraux byzantins](https://fr.wikipedia.org/wiki/Problème_des_généraux_byzantins) ([en](https://en.wikipedia.org/wiki/Byzantine_fault))
* ["The Byzantine Generals Problem"](https://www.microsoft.com/en-us/research/publication/byzantine-generals-problem/?from=http%3A%2F%2Fresearch.microsoft.com%2Fen-us%2Fum%2Fpeople%2Flamport%2Fpubs%2Fbyz.pdf), article de Lamport
  
## Lectures

* [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/), en particulier la partie sur la concurrence ([introduction](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf)).
* [The Little Book of Semaphores](https://greenteapress.com/wp/semaphores/)