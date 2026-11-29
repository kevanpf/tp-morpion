# Morpion en C

Un jeu de morpion (tic-tac-toe) en ligne de commande, écrit en C. Vous jouez avec les `X` contre l'ordinateur, qui joue avec les `O`.

Projet réalisé seul dans le cadre de mon Bachelor Informatique à Coda.

## Lancer le jeu

Il faut `gcc` et `make` (inclus sur macOS avec les Command Line Tools, ou via `build-essential` sur Linux).

```bash
git clone https://github.com/kevanpf/tp-morpion.git
cd tp-morpion
make
./morpion
```

`make clean` supprime l'exécutable.

## Comment jouer

Les cases sont numérotées de 0 à 8 :

```
 0 | 1 | 2
---+---+---
 3 | 4 | 5
---+---+---
 6 | 7 | 8
```

Entrez le numéro d'une case libre. Le jeu refuse une case hors de la grille ou déjà occupée, puis annonce la victoire, la défaite ou le match nul.

## Choix de programmation

**La grille est un simple tableau de 9 caractères** (`char tab[9]`) plutôt qu'un tableau à deux dimensions. Une case vide vaut `' '`.

Ce choix simplifie la saisie (le joueur tape un seul nombre) et la vérification de victoire se fait par calcul d'indices :

- **lignes** : on part de `i = 0, 3, 6` et on teste `i`, `i + 1`, `i + 2` ;
- **colonnes** : on part de `i = 0, 1, 2` et on teste `i`, `i + 3`, `i + 6` ;
- **diagonales** : `0, 4, 8` et `2, 4, 6`.

La même fonction `verifier_victoire(tab, symbole)` sert pour le joueur et pour l'ordinateur.

**Le code est découpé en fonctions courtes**, déclarées dans `tic-tac-toe.h` : affichage, vérification de victoire, grille pleine, coup de l'ordinateur.

**Compilation stricte** : le `Makefile` compile avec `-Wall -Wextra -std=c11`.

## Limites et pistes d'amélioration

- L'ordinateur joue dans la première case libre. Prochaine étape : le faire gagner quand il peut, bloquer le joueur, puis implémenter un algorithme minimax.
- Une saisie non numérique arrête le programme. Il faudrait vider l'entrée et redemander.
- Séparer le code en `main.c` et `morpion.c`.

## Aide extérieure

Voir [AIDE_EXTERIEURE.md](AIDE_EXTERIEURE.md) : j'ai demandé à ChatGPT de me guider étape par étape et de m'indiquer les notions à utiliser, sans me donner le code.
