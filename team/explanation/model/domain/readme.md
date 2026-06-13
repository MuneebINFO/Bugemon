# Package : ulb.model.domain

## 1. Responsabilité du package

Ce package contient le modèle de domaine principal du jru. Il représente les entités et les règles internes des Bugemons : leurs statistiques, leurs compétences, leurs effets, leur progression de niveau et l'état du combat.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `BattleState` | Représente les phases successives d'un combat. ||
| `Bugemon` | Modélise un Bugemon avec statistiques, compétences, niveau et statut. | Dépend de `Statistics`, `Skill`, `Status`, `Level`, `Element`, `Effect`, `Bonus`, `Stat`. |
| `Skill` | Représente une capacité de combat avec puissance, précision, priorité et effets. | Dépend de `Effect` et `Element`. |
| `Statistics` | Stocke les valeurs de base et courantes de combat (HP, attaque, défense, initiative, magie). | Utilisée par `Bugemon` pour augmenter ses statistiques lorsqu'il monte de niveau. |
| `Level` | Gère le niveau, l'expérience et les seuils de progression. | Utilisé par `Bugemon` pour la progression. |
| `GameMode` | Décrit le mode de jeu actif, Free Battle ou NO Tower ||
| `Element` | Définit les types élémentaires des Bugemons et des compétences. | Utilisé par `Bugemon` et `Skill` pour les interactions élémentaires. |
| `Effect` | Modèle des effets de combat avec seulement les type permis qui peuvent l'implémenter. | Permet d'unifier les implémentations d'effets de combat. |
| `HealingEffect` | Effet de soins appliqué à un `Bugemon` en combat. | Implémente `Effect`. |
| `StatModifierEffect` | Effet de modification de statistiques temporaires. | Implémente `Effect`. |
| `ResetMalusEffect` | Effet de remise à zéro des malus. | Implémente `Effect`. |
| `RemoveStatusEffect` | Effet de retrait des statuts négatifs. | Implémente `Effect`. |
| `Target` | Enumère les cibles possibles des effets (`CASTER`, `OPPONENT`, `TEAM`). | Utilisé par les effets pour déterminer la cible. |
| `Status` | Gère les modifications de statuts temporaires et leurs multiplicateurs. | Utilisé par `Bugemon` pour appliquer les effets de combat. |
| `Stat` | Énumère les types de statistiques modifiables. | Utilisé par `Status` et `StatModifierEffect`. |

## 3. Position dans l’architecture

### Couche

Ce package appartient à la couche Modèle. Il contient les objets métier de base. Les Bugemons et ce qui touche à leur gestion des combats.

### Communication avec les autres packages

- Il est consommé par les services et contrôleurs de combat pour exécuter les règles métier.
- Il est utilisé dans une grande partie des packages dû à son rôle central.

### Données manipulées

Les principaux objets manipulés sont :

- `Bugemon`
- `Skill`
- `Effect`
- `Status`
- `Statistics`
- `Level`
- `Element`
- `BattleState`

## 4. Analyse MVC

Le package respecte la séparation MVC en isolant la logique métier du rendu et du contrôle.

## 5. Audit de qualité

### Méthodes dépassant 15 lignes

| Classe | Méthode | Justification |
| --- | --- | --- |
Aucune méthode ne dépasse la limite recommandée de 15 lignes.

### Refactorings principaux effectués

1. Réduction de la responsabilité de la classe `Bugemon`.
2. Séparation clair pour `Effect`, seuls les types explicitement autorisés peuvent l’implémenter.


## 6. Points de vigilance restants

- Si de nouvelles règles de combat apparaissent, envisager l'extraction d'un service métier dédié à la gestion des compétences et des effets pour ne pas surcharger `Bugemon`.
- `Level` mélange calculs d'XP et règles de progression ; ce calcul pourrait être isolé dans une classe utilitaire pour faciliter les tests.


## 7. Résumé pour un nouveau développeur

Commence par `Bugemon`, qui représente le personnage de combat et orchestre ses compétences, son niveau et son statut. Ensuite, consulte `Skill` et les implémentations d'`Effect` pour comprendre comment les actions se traduisent en effets de bataille. Regarde `Status` et `Statistics` pour saisir le calcul des modificateurs temporaires. Ce package est conçu comme une base métier indépendante de la présentation.