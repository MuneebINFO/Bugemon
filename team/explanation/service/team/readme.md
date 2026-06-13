# Package : service/team

## 1. Responsabilite du package

Ce package gere les operations de service autour des equipes.
Il cree les equipes ennemies a partir du catalogue et fournit un gestionnaire memoire pour les equipes du joueur.
Il ne doit pas contenir d'affichage, de persistance directe ou de logique de combat.

## 2. Inventaire des classes

| Classe | Role principal | Dependance critique |
| --- | --- | --- |
| `EnemyTeamFactory` | Cree une equipe ennemie aleatoire et reproductible a partir du catalogue. | `IGameRepository` |
| `TeamManagement` | Maintient une collection memoire d'equipes et expose les operations de creation, renommage et suppression. | `Team` |

## 3. Position dans l'architecture

### Couche

Ce package appartient a la couche **Service**. Il manipule des objets du modele `Team` sans connaitre la vue.

### Communication avec les autres packages

`BattleSystem` utilise `EnemyTeamFactory` pour preparer une equipe ennemie.
Les controleurs de selection et d'edition d'equipe utilisent `TeamManagement` pour organiser les equipes affichees.
La persistance reste deleguee aux repositories.

### Donnees manipulees

- `Team`
- `Bugemon`
- `Element`
- catalogue de Bugemons fourni par `IGameRepository`

## 4. Analyse MVC

Le package ne depend pas de JavaFX.
Il ne construit aucun composant graphique et ne sauvegarde pas directement les donnees.
Les vues passent par les controleurs, qui utilisent ce package pour manipuler les equipes.

## 5. Audit de qualite

### Methodes depassant 15 lignes

Aucune methode ne depasse la limite recommandee de 15 lignes.

### Refactorings principaux effectues

1. Extraction de la selection des Bugemons valides dans `EnemyTeamFactory`.
3. Remplacement de l'import wildcard dans `TeamManagement`.
4. Extraction des controles `canAddTeam`, `isEmptyTeam` et `hasName`.

## 6. Points de vigilance restants

- `TeamManagement` reste un gestionnaire memoire simple : il ne valide pas tous les cas metier complexes d'edition d'equipe.
- La taille maximale de cinq equipes est imposee dans le service et doit rester coherente avec l'interface.

## 7. Resume pour un nouveau developpeur

Lire `EnemyTeamFactory` pour comprendre la creation d'adversaires.
Lire `TeamManagement` pour comprendre les operations disponibles sur la liste d'equipes.
Toute sauvegarde ou lecture durable doit rester dans les repositories, pas dans ce package.
