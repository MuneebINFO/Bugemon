# Package : view/menu/teamEdition

## 1. Responsabilité du package

Ce package gère l'écran d'édition d'équipe : ajout et retrait de Bugemons, sélection des attaques équipées, et aperçu détaillé du Bugemon sélectionné.
Il affiche une grille des Bugemons disponibles, les six emplacements de l'équipe, et un panneau de détail avec stats, capacités spéciales et liste des attaques.
Il ne contient aucune logique métier — tout est délégué au contrôleur via l'interface `Listener`.

## 2. Inventaire des classes

| Classe | Rôle principal                                                                                                                                                                                   | Dépendance critique |
| --- |--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------| --- |
| `TeamEditionView` | Point d'entrée FXML. Définit tous les types de données partagés avec le contrôleur (`BugemonCardData`, `SkillData`, `BugemonPreviewData`, `SkillDescriptionData`). Orchestre les quatre helpers. | `Listener`, `Status`, records imbriqués |
| `TeamEditionBugemonGrid` | Construit et gère la grille FlowPane des cartes Bugemon disponibles, incluant l'animation de sélection aléatoire et le slot central "?".                                                         | `TeamEditionView.BugemonCardData`, `TeamEditionView.Listener` |
| `TeamEditionBugemonPreview` | Gère le panneau de détail du Bugemon sélectionné : sprite, stats, labels domaine/transformation. Délègue le rendu des compétences via un callback `Consumer`.                                    | `TeamEditionView.BugemonPreviewData`, `TeamEditionView.SkillData` |
| `TeamEditionSkillsPanel` | Gère le sous-panneau liste des attaques (détail d'une attaque).                                                                                                                                  | `TeamEditionView.SkillData`, `TeamEditionView.Listener` |
| `TeamEditionKeyNav` | Navigation clavier complète : flèches entre cartes, emplacements d'équipe et bouton retour. Gestion du double-appui Entrée sur les slots.                                                        | `TeamEditionView.Listener`, `TeamEditionView.BugemonCardData` |
| `SkillDescriptionFormatter` | Formate un `TeamEditionView.SkillDescriptionData` en texte multi-lignes lisible (élément, puissance, précision, priorité, effets). Classe utilitaire package-private.                            | `TeamEditionView.SkillDescriptionData` |

## 3. Position dans l'architecture

### Couche

Ce package appartient à la couche **Vue**. Il ne contient aucune logique métier ni d'accès aux données.

### Communication avec les autres packages

La vue reçoit ses données via des appels directs depuis `TeamEditionController` et `BugemonPreviewBuilder`.
Elle renvoie les actions du joueur (sélection de Bugemon, ajout/retrait, toggle d'attaque, retour) via l'interface `Listener` imbriquée dans `TeamEditionView`.

### Données manipulées

- `BugemonCardData` (id, nom, accessibilité)
- `BugemonPreviewData` (stats, niveau, capacités spéciales, liste de compétences)
- `SkillData` (id, nom, description, état équipé)
- `SkillDescriptionData` (description, élément, puissance, précision, effets)

Tous ces types sont des records imbriqués dans `TeamEditionView`, DTOs de présentation définis du côté vue.

## 4. Analyse MVC

Le package respecte le pattern Listener, aucune vue ne prend de décision métier.
`TeamEditionView` définit plusieurs records imbriqués utilisés directement par `BugemonPreviewBuilder` dans la couche contrôleur : couplage structurel acceptable, ces records sont des DTOs de présentation.
`TeamEditionBugemonPreview` est découplé de `TeamEditionSkillsPanel` via un callback `Consumer<List<SkillData>>` injecté à la construction, les deux helpers ne se connaissent pas directement.

