# Package : service/audio

## 1. Responsabilite du package

Ce package gere la lecture des sons du jeu a partir des ressources du classpath.
Il fournit des lecteurs pour les effets sonores ponctuels et pour les musiques bouclees.
Il ne gere ni les interactions utilisateur, ni la decision de jouer tel ou tel son.

## 2. Inventaire des classes

| Classe | Role principal | Dependance critique |
| --- | --- | --- |
| `SoundSupport` | Point d'entree de creation des lecteurs audio apres verification des ressources. | `AudioResourceNotFoundException` |
| `JLayerSoundPlayer` | Lit un son MP3 une seule fois dans un thread de fond. | `Player` de JLayer |
| `LoopingSoundPlayer` | Relance un MP3 tant que la boucle est active et permet son arret. | `Player` de JLayer |
| `AudioResource` | Centralise la verification et l'ouverture des ressources audio du classpath. | Classpath Java |

## 3. Position dans l'architecture

### Couche

Ce package appartient a la couche **Service**. Il encapsule les details techniques de lecture audio et expose des objets simples utilises par les controleurs.

### Communication avec les autres packages

`SoundController` utilise `SoundSupport` pour charger les sons configures dans `Configuration`.
Les erreurs importantes sont signalees avec les exceptions du package `ulb.exception`.
Les classes de vue n'appellent pas directement ce package.

### Donnees manipulees

- chemins de ressources audio MP3 ;
- flux d'entree du classpath ;
- lecteurs JLayer.

## 4. Analyse MVC

Le package ne depend pas de JavaFX et ne contient aucune logique graphique.
Il reste utilisable sans lancer l'interface utilisateur.
La decision metier ou UI de jouer un son reste dans le controleur qui orchestre l'ecran courant.

## 5. Audit de qualite

### Methodes depassant 15 lignes

Aucune methode ne depasse la limite recommandee de 15 lignes.

### Refactorings principaux effectues

1. Extraction de la recherche de ressources audio dans `AudioResource`.
2. Suppression de la duplication entre les lecteurs one-shot et boucle.
3. Fermeture explicite des flux audio via `try-with-resources`.
4. Nettoyage des imports inutiles.

## 6. Points de vigilance restants

- Les lecteurs restent simples et ne gerent pas encore le volume par piste.

## 7. Resume pour un nouveau developpeur

Commencer par `SoundSupport`, qui fabrique les lecteurs utilises par le controleur.
`JLayerSoundPlayer` sert aux effets ponctuels, tandis que `LoopingSoundPlayer` sert aux sons continus.
Toute modification d'acces aux fichiers audio doit passer par `AudioResource`.
