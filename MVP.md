
Temmerman François
Vandenede Kevin
2TL2-3

# BLACKJACK 

## Rappel des règles du blackjack:

Le principe du black jack est assez simple, il se joue avec 6 jeux de cartes mélanger, les joueurs misent sur un emplacement (mise minimale 5€), une fois toutes les mises sont en places le croupier distribue une carte par emplacement(où il y a une mise)puis une carte à la banque la banque ensuite de nouveau une carte par emplacement,le joueur qui est le plus proche de 21 sans le dépasser remporte le jeu, celui qui obtient 21 remporte le blackjack.Si le joueur dépasse 21 il perd.Le joueur peut demander autant de cartes qu'il le veut tant qu'il est en dessous de 21.La banque quant à elle tire une carte tant que la somme de ses cartes ne vaut pas 17, une fois 17 elle ne prend plus de carte.

## Fonctionnement de l'application :

Enregistrer un jouer avec son nom pour pouvoir enregistrer le nombre de parties joué et le montant des gains et/ou pertes ainsi que le montant total, ces données seraient stocké en base de données MySQL depuis le code Python afinde pouvoir être conservée même après l’arrêt du programme.

### Modes de jeux:

•Solo on joue contre la banque
•Multijoueur en local on choisit un nombre d’adversaire et l’ordinateur mets sur la table des joueurs fictifs
•Multijoueur en réseau on peut jouer avec ses potes qui se trouvent sur le même réseau (en LAN)
•Temps, où on décide d’une limite de temps de jeu pour limiter les abus. 

Mise d’argent pour rendre le jeu plus réaliste, on octroie une somme lorsque le joueur crée son compte,si celui-ci en gagne l’argent s’ajoutera à son montant reçu initialement, s’il en perd et arrive à 0 il pourra« recharger son compte»ceci sera possible seulement une fois arrivé à 0 pour rendre le jeu plus intéressant.
Pour l’affichage on pense à un affichage relativement simple, un fond vert rappelant le tapis de jeux des« places» que prendront les joueurs. Sur le tapis on aura donc les cartes de chaque sur chaque emplacement ainsi que celles de la banque et les jetons des joueurs représentant les mises. Le joueur après avoir placer sa mise et la distribution des premières cartes aura des options quand ce sera à son tour de jouer qui seront,demander une carte, arrêter la main, le joueur pourra arrêter de jouer dès qu’il le souhaite, à la fin de la main en cours il sera donc retiré de la table.
