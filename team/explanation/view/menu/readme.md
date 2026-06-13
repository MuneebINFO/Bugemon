# Package : view/menu

## 1. Responsabilité du package

Ce package gère les vues des écrans de navigation globale de l'application : connexion, menu principal, classement et paramètres.
Il intervient avant qu'une partie démarre (login, sélection du mode) et sur les actions transversales (classement, paramètres).
Il ne doit pas contenir de logique métier ni de navigation, tout est délégué aux contrôleurs via les interfaces `Listener`.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `LoginView` | Affiche le formulaire de connexion/inscription avec validation côté client avant de notifier le listener. | `LoginListener` |
| `MainMenuView` | Affiche le menu principal avec deux panneaux (accueil / sélection du mode) et gère la navigation clavier entre les boutons. | `MainMenuListener` |
| `LeaderboardView` | Affiche la liste classée des entrées avec navigation clavier et mise en évidence des trois premiers rangs. | `LeaderboardListener` |
| `SettingsView` | Affiche l'écran des paramètres avec un bouton retour et la touche Échap câblée au niveau de la scène. | `Listener` |

## 3. Position dans l'architecture

### Couche

Ce package appartient à la couche **Vue**. Il ne contient aucune logique métier ni d'accès aux données.

### Communication avec les autres packages

Le package reçoit les données à afficher depuis les contrôleurs (`LeaderboardController`, `MainMenuController`, etc.) via des appels directs aux méthodes publiques des vues.
Il renvoie les actions du joueur (clic, saisie, touche) aux contrôleurs via les interfaces `Listener` définies dans chaque vue.

### Données manipulées

- `LeaderboardEntry` (affichage des scores)
- `String` (nom d'utilisateur, mot de passe, messages d'erreur)

## 4. Analyse MVC

Le package ne dépend pas de la couche contrôleur ni de la couche modèle directement.
Chaque vue définit son propre contrat via une interface `Listener` imbriquée, les contrôleurs implémentent ces interfaces sans que les vues les connaissent.
`LoginView` contient de la validation de saisie (champs vides, mot de passe trop court) : c'est de la validation de présentation, pas de la logique métier, ce qui est acceptable dans la vue.
`MainMenuView` gère la commutation entre ses deux panneaux (`panelMain` / `panelGame`) en interne : c'est de l'état UI pur, sans impact sur le modèle.
