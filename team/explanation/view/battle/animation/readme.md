# Package : `ulb.view.battle.animation`

## 1. Responsabilité du package

Ce package est responsable des animations d’attaque élémentaires du combat (création des nœuds JavaFX, timelines, orchestration visuelle et nettoyage des nœuds en fin d’animation).  
Il intervient lorsqu’une attaque est jouée dans la vue de combat.  
Il ne doit pas gérer les règles métier du combat (dégâts, ordre des tours, validation des actions).

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `ElementAnimationPlayer` | Point d’entrée public pour jouer une animation élémentaire. | Utilise `Element`, `ImageView`, `AnchorPane` et délègue aux classes `*Animation`. |
| `ElementAnimation` | Base abstraite commune (helpers de création/suppression/`Timeline`). | Dépend de `AnimationUtils` et de `AnchorPane`. |
| `AnimationUtils` | Outils partagés de fabrication de formes et keyframes. | Dépend de JavaFX (`KeyFrame`, `KeyValue`, `Node`, formes). |
| `PyroAnimation` | Animation spécifique des attaques feu. | Hérite de `ElementAnimation`. |
| `AquaAnimation` | Animation spécifique des attaques glace/eau. | Hérite de `ElementAnimation`. |
| `FloraAnimation` | Animation spécifique des attaques plante. | Hérite de `ElementAnimation`. |
| `MechaAnimation` | Animation spécifique des attaques mecha. | Hérite de `ElementAnimation`. |
| `LightAnimation` | Animation spécifique des attaques lumière/all. | Hérite de `ElementAnimation`. |
| `ShadowAnimation` | Animation spécifique des attaques ombre. | Hérite de `ElementAnimation`. |

## 3. Position dans l’architecture

### Couche

Ce package appartient à la couche **Vue** (JavaFX), avec un aspect **utilitaire** interne (`AnimationUtils`).

### Communication avec les autres packages

Le package est appelé depuis la vue/contrôleur de combat via `ElementAnimationPlayer`.  
Il lit le type d’élément (`ulb.model.domain.Element`) pour sélectionner l’animation adaptée.  
Il ne renvoie pas de données métier : il exécute un effet visuel puis déclenche un callback de fin.

### Données manipulées

Les principaux objets manipulés sont :

- `Element`
- `Animation`
- `AnchorPane`
- `ImageView`
- `Circle`, `Polygon`, `Rectangle`, `KeyFrame`

## 4. Analyse MVC

La séparation MVC est respectée : ce package contient uniquement de la logique d’affichage/animation JavaFX.  
Il ne calcule pas les dégâts, ne modifie pas l’état métier du combat et ne dépend pas des services métier.  
Le déclenchement reste piloté par la couche de coordination (vue/contrôleur), ce qui garde le découplage avec le modèle.

## 5. Résumé pour un nouveau développeur

Pour comprendre ce package, commencer par `ElementAnimationPlayer` (point d’entrée), puis `ElementAnimation` (helpers communs), et enfin une classe concrète (`PyroAnimation`, `AquaAnimation`, etc.) pour voir un effet complet.  
Chaque classe concrète ne doit gérer que la chorégraphie visuelle JavaFX de son élément, sans logique métier de combat.
