# Package : event

## 1. Responsabilité du package

Ce package sert de couche de communication événementielle entre les services métier et les contrôleurs/vues. Il applique le pattern Observer via des records d’événements et des interfaces listeners. Il ne contient pas de logique métier ni de dépendance JavaFX, ce qui respecte correctement la séparation MVC. 

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `BattleEndEvent` | Record : événement émis quand une bataille se termine. Contient le résultat (victoire/défaite). | Aucune dépendance. |
| `LevelUpEvent` | Record : événement émis quand un Bugemon gagne un niveau. Contient le Bugemon qui a progressé. | Utilise `Bugemon` du modèle. |
| `BattleMessage` | Record : message d'action du combat émis en temps réel (attaque, dégât, guérison, etc.). Contient texte, couleur, type, effets sonores. | Utilise `BattleMessageType` et `Element`. |
| `BattleMessageType` | Enum : définit les différents types de messages de combat| Aucune dépendance. |
| `BattleEndListener` | Interface : définit l’action à exécuter lorsqu’une bataille se termine.| Dépend de `BattleEndEvent`. |
| `LevelUpListener` | Interface : permet de réagir lorsqu'un Bugemon gagne un niveau. | Dépend de `LevelUpEvent`. |
| `MessageListener` | Interface : permet de réagir lorsqu'un message de combat est envoyé. | Dépend de `BattleMessage`. |

## 3. Position dans l'architecture

### Couche

Ce package appartient à la couche java/ulb/event. Il sert à faire circuler des événements entre les différentes parties de l’application tout en gardant un faible couplage entre elles.

### Communication avec les autres packages

- **Émetteurs** : `BattleSystem` (service/battle) émet tous les événements.
- **Écouteurs** : `BattleTurnHandler`, `ApplicationController`, `GameMenuView` implémentent les listeners.
- **Flux** : Services métier (battle) -> Event -> Listeners (Controller/View) -> Action/Navigation.

### Données manipulées

Les principaux objets qui passent par ce package :

- `Bugemon` — qui a level-up
- `BattleState` — résultats du combat (victoire/défaite)
- `Element` — type d'élément pour les animations d'attaque
- Chaînes de caractères formatées — messages colorés

## 4. Analyse MVC

**Respect de la séparation MVC** :
- Ce package ne dépend pas de JavaFX ni d'aucune couche spécifique.

- Les émetteurs (services métier) sont complètement découplés des écouteurs (contrôleurs/vues).

- Les interfaces listeners sont définies dans le package event, puis implémentées par des contrôleurs ou des vues qui souhaitent réagir aux événements.

## 5. Audit de qualité

### Méthodes dépassant 15 lignes

Aucune méthode ne dépasse 15 lignes.

## 6. Résumé pour un nouveau développeur

Pour comprendre ce package, commence par les records `BattleEndEvent`, `LevelUpEvent` et `BattleMessage`, car ce sont eux qui transportent les informations entre les différentes parties du programme. Ensuite, regarde les interfaces `BattleEndListener`, `LevelUpListener` et `MessageListener` qui définissent comment recevoir ces événements. Enfin, observe où les événements sont utilisés : `BattleSystem` les émet, tandis que les contrôleurs et vues les écoutent pour déclencher des actions ou mettre à jour l’interface. Le but principal de ce package est de permettre la communication entre composants sans créer de dépendances directes entre eux.