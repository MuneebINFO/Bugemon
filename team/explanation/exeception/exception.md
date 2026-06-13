# Package : exception

## 1. Responsabilite du package

Ce package regroupe les exceptions custom de l'appli.
L'idee c'est de rendre les erreurs plus lisibles qu'un `NullPointerException` perdu dans la stacktrace, et surtout de savoir direct "quoi a foire" (audio, DB, ecran, battle, ...).

En gros: une exception sert a signaler un cas anormal (bug, mauvaise config, ressource manquante, echec de lecture/ecriture). C'est utile quand on ne peut pas continuer proprement, ou quand on veut faire remonter l'info a un niveau plus haut (controller / screen manager) pour afficher un message ou revenir au menu.

## 2. Inventaire des exceptions

| Exception | Type | Quand ca arrive (idee) |
| --- | --- | --- |
| `AudioException` | checked (`Exception`) | base de toutes les erreurs audio. |
| `AudioPlaybackException` | checked | decode/lecture audio qui plante (fichier corrompu, codec, etc.). |
| `AudioResourceNotFoundException` | checked | ressource audio introuvable sur le classpath. |
| `GameDataLoadingException` | checked | chargement des donnees au demarrage qui echoue (seed, DB read, etc.). |
| `DbNotConfiguredException` | unchecked (`IllegalStateException`) | config DB manquante (url/user/password). |
| `ScreenLoadingException` | checked | echec de chargement d'un ecran FXML. |
| `SeedFileException` | unchecked (`IllegalStateException`) | le seed SQL ne peut pas etre ouvert/lu. |
| `TeamPersistenceException` | checked | sauvegarde/chargement d'une team qui echoue. |
| `MissingSkillException` | unchecked (`RuntimeException`) | skill manquante (souvent bug d'affichage/initialisation en battle). |
| `MissingLevelUpBugemonException` | unchecked (`IllegalStateException`) | l'ecran level-up s'ouvre alors qu'on a aucun bugemon valide pour le flow. |

Remarque: les exceptions "checked" forcent a etre catch/declares. Les "unchecked" (Runtime/IllegalState) c'est plutot pour un etat impossible ou un bug (fail fast).

## 3. Ou c'est utilise dans l'archi

- Couche UI / navigation: `ScreenLoadingException` remonte quand un FXML foire. En general on catch au niveau du `ScreenManager` / `ApplicationController` pour eviter un crash brutal.
- Couche data/infrastructure: `TeamPersistenceException`, `GameDataLoadingException`, `DbNotConfiguredException`, `SeedFileException` -> problemes DB / fichiers.
- Couche battle: `MissingSkillException` et `MissingLevelUpBugemonException` -> invariant casse cote combat/level-up.

## 4. Pourquoi garder `MissingLevelUpBugemonException` ?

Oui c'est pertinent de la garder, meme si "en theorie" un joueur ne doit jamais la voir.
Son role c'est de proteger un invariant: si on est sur l'ecran `LEVELUP`, on doit avoir un bugemon a level up (ou au minimum un bugemon actif).

Sans ca, on risque :
- un `NullPointerException` plus loin (donc plus dur a debug),
- ou un ecran level-up qui s'affiche vide / flow bloque.

Donc c'est une exception "debug + securite" : ca dit clairement pourquoi on est dans un etat impossible.

## 5. Ameliorations

- Dans `MissingLevelUpBugemonException`, l'exception herite de `IllegalStateException` au lieu de `RuntimeException` vu que c'est un etat que le systeme ne doit jamais atteindre (c'est pas une erreur "normale" a gerer).
- `DbNotConfiguredException` est une erreur de configuration applicative, pas une erreur JDBC. Du coup elle herite de `IllegalStateException` (et pas `SQLException`) et on la catch au demarrage (dans `Main`) pour afficher une erreur claire.
- Les exceptions qui sont wrappees (ex: `ScreenLoadingException`, `AudioException` -> `IllegalStateException`) gardent maintenant systematiquement la `cause` via des constructeurs `(message, cause)`. Ca evite de perdre la vraie origine dans la stacktrace.
- Point a surveiller: idealement, quand une exception remonte en UI, on log + on renvoie l'utilisateur vers un ecran safe (menu / fin de combat) au lieu de juste crasher.
