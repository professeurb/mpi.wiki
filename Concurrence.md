# Ce que dit le programme

* Notion de fils d’exécution. Non-déterminisme de l’exécution.
    * Les notions sont présentées au tableau en privilégiant le pseudo-code&nbsp;; elles sont mises en œuvre au cours de travaux pratiques en utilisant les bibliothèques POSIX `pthread` (en langage C) ou `Thread` (en langage OCaml), au choix du professeur, selon les modalités précisées en annexe. On s’en tient aux notions de base&nbsp;: création, attente de terminaison.
* Synchronisation de fils d’exécution. Algorithme de Peterson pour deux fils d’exécution. Algorithme de la boulangerie de Lamport pour plusieurs fils d’exécution.
    * On illustre l’importance de l’atomicité par quelques exemples et les dangers d’accès à une variable en l’absence de synchronisation. On présente les notions de mutex et sémaphores.

> Les concepts sont illustrés sur des schémas de synchronisation classiques&nbsp;: rendez-vous, producteur-consommateur. Les étudiants sont également sensibilisés au non-déterminisme et aux problèmes d’interblocage et d’équité d’accès, illustrables sur le problème classique du dîner des philosophes.

# Liens utiles

## Bibliothèques
### `pthread`
  * [Présentation détaillée à CMU](https://www.cs.cmu.edu/afs/cs/academic/class/15492-f07/www/pthreads.html)
### `Thread`
* [API](https://ocaml.org/api/Thread.html)