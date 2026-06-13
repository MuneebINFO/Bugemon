# Remarques groupe 2

- Manque de documentation
- supprimez le fichier  `exit` à la racine

## ScreenManager.java

- Aucune documentation

```Java
    public void menuHandler(MenuState state) {
        currentState = state;

        if (stage == null) {
            return;
        }

        try {
            switch (state) {
                case MAIN -> showMainMenu();
                case TEAM_SELECT -> showTeamSelection();
                case GAME -> showGame();
                case TEAM_MANAGER -> showTeamManager();
                case END_BATTLE -> showEndBattle();
                case PARTY -> showPartySelection();
                case LEVELUP -> showLevelup();
                case INVENTORY -> showInventorySelection();
            }
        } catch (IOException e) {
            LOGGER.log(Level.SEVERE, "Unable to load screen " + state, e);
            throw new IllegalStateException("Unable to load screen " + state, e);
        }
    }
```

- Toujours pas de gestion des exceptions, `IllegalStateException` est une RuntimeException
- `getGameRepository` et `ensureGameRepositoryInitialized`non utilisées
- Violation du SRP:
  - Votre classe devrait uniquement faire `Manages screen transitions and wires each view with its controller.`
  - Vous avez rajouté `GameRepository gameRepository;` et `BattleController battleController;` et des méthodes liées `startGameWithTeam`, `initializeGameRepository` qui n'ont rien à faire ici.
- Ca paraissait très bizarre que vous passiez du javafx à un autre controller `this.battleController = new BattleController(this, gameRepository, new JavaFxTaskScheduler());` et effectivement dans BattleController vous n'utilisez pas le scheduler. Enlevez-le.

```Java
    private void initializeGameRepository() {
        if (gameRepositoryInitialized) {
            return;
        }

        try {
            gameRepository.initialize(
                    Configuration.JSON_FILESYSTEM_PATH + "/attaques.json",
                    Configuration.JSON_FILESYSTEM_PATH + "/bugemons.json",
                    Configuration.JSON_FILESYSTEM_PATH + "/objets.json"
            );
            gameRepositoryInitialized = true;
        } catch (IOException e) {
            throw new IllegalStateException(
                    new GameDataLoadingException("Unable to load the core JSON game data.", e)
            );
        }
    }
```

A nouveau pas de gestion d'exceptions

## Main.java

```Java
    @Override
    public void start(Stage primaryStage) {
        ScreenManager screenManager = new ScreenManager(primaryStage);
        screenManager.menuHandler(ScreenManager.MenuState.MAIN);
        primaryStage.setTitle(GAME_TITLE);

        primaryStage.show();
    }
```

- Votre problème est que Main instancie directement ScreenManager et ensuite c'est à ScreenManager de tout faire.
  - Vous pouvez choisir d'initialiser certaines choses dans le main si besoin
  - Ou généralement l'architecture prvivilégiée est d'avoir un controller de controller qui est créé en premier.
  - C'est lui qui se charge d'initaliser (p.e. bdd), de garder le contexte, etc...
  - Plus besoin non plus de passer `ScreenManager` à presque tous les controllers, ils ont juste besoin de connaitre le "premier" controlle et tou passe par lui.
  - Attention par contre à ne pas tout mettre dans cette classe par facilité, pour avoir des semblables de variables globales. Si elle devient trop grande vous pouvez encore ajouter une couche de controllers.

## BattleController.java

```Java
// BattleController.java
    public BattleController(ScreenManager screenManager, GameRepository gameRepository, TaskScheduler taskScheduler) {
        this.screenManager = screenManager;
        this.gameRepository = gameRepository;
        this.battleSystem = new BattleSystem(gameRepository);

        battleSystem.setOnBattleEnd(this::queueBattleEnd);
        battleSystem.setOnMessageUpdate(message -> {
            if (gameMenuView != null) {
                gameMenuView.updateMessage(toViewMessage(message));
            }
        });
        battleSystem.setOnLevelUp(this::queueLevelUpScreen);
    }

//BattleSystem.java
    private Consumer<Boolean> onBattleEnd;
    private Consumer<BattleMessage> messageUpdate;
    private Consumer<Bugemon> onLevelUp;

    public void setOnBattleEnd(Consumer<Boolean> action) {
        this.onBattleEnd = action;
    }

    public void setOnMessageUpdate(Consumer<BattleMessage> action) {
        this.messageUpdate = action;
    }

    public void setOnLevelUp(Consumer<Bugemon> action) {
        this.onLevelUp = action;
    }
```

- Pattern Observer, mais pas très explicite / lisible. Utilisez des interfaces. Vous aurez dans `BattleController` qqch du style `public class BattleController implements GameMenuView.Listener, BattleSystem.Listener {...}` et `battleSystem.setlistener(this)` (comme pour les vues)

```Java
    public void setGameMenuView(GameMenuView gameMenuView) {
        this.gameMenuView = gameMenuView;

        if (gameMenuView != null) {
            gameMenuView.setListener(this);
            gameMenuView.setOnDialogQueueEmpty(this::unlockBattleControlsIfReady);
            refreshBattleUI();
        }
    }
```

- Utiliser le pattern Observer de deux manières différentes à la suite (Consumer / interface) est très bizarre. Vous pouvez séparer les actions utilisateur des actions "JavaFX" avec deux listeners différents pour la lisibilité si vous le voulez, mais n'utilisez pas les Consumers.

```Java
// BattleController.java
    public void setUpBattle() {
        pendingBattleEnd = false;
        pendingLevelUpScreen = false;

        Team playerTeam = battleSystem.getPlayerTeam();
        List<Bugemon> bugemonsInTeam = playerTeam == null ? List.of() : playerTeam.getMembers();
        if (playerTeam == null || bugemonsInTeam.isEmpty()) {
            playerTeam = buildFallbackPlayerTeam();
            battleSystem.setPlayerTeam(playerTeam);
        }

        ensureTeamHasSkills(playerTeam);

        Team finalPlayerTeam = playerTeam;
        finalPlayerTeam.getInventory().clear();
        gameRepository.getStartingInventory().forEach((object, quantity) -> {
            for (int i = 0; i < quantity; i++) {
                finalPlayerTeam.getInventory().addObject(object);
            }
        });

        Team enemyTeam = buildEnemyTeam(playerTeam.size());
        ensureTeamHasSkills(enemyTeam);

        battleSystem.setUpBattle(playerTeam, enemyTeam);
        battleInitialized = true;

        refreshBattleUI();
        showMainBattleMenu();

        if (gameMenuView != null) {
            gameMenuView.updateMessage("Welcome to the arena! Let the fight begin.", "black");
        }
    }
```

- Devrait en grande partie se trouver dans le modèle, le controller doit juste agir en "chef d'orchestre", ce n'est pas à lui de faire la logique métier, i.e. de créer l'équipe adverse, remplir l'inventaire d'équipe etc...

```Java
    public void refreshBattleUI() {
        if (gameMenuView == null) {
            return;
        }

        Bugemon player = battleSystem.getActiveBugemonOfPlayer();
        Bugemon enemy = battleSystem.getActiveBugemonOfEnemy();
        gameMenuView.refreshBattle(player, enemy);

        if (player != null) {
            List<Skill> skills = player.getSkills();
            gameMenuView.setNameSkill1(getSkillName(skills, 0));
            gameMenuView.setNameSkill2(getSkillName(skills, 1));
            gameMenuView.setNameSkill3(getSkillName(skills, 2));
        } else {
            gameMenuView.setNameSkill1("-");
            gameMenuView.setNameSkill2("-");
            gameMenuView.setNameSkill3("-");
        }
    }
```

- Grosse incohérence ici, vous autorisez la vue à accéder au type `Bugemon` pour aller chercher le sprite, le hp etc..., mais par contre c'est le controller qui doit donner les noms des skills.
- Je préfère envoyer l'objet entier, idéalement en utilisant un DTO (vous pouvez p.e. créer des record), mais la seconde option est correcte aussi, vous devez juste être capables de défendre votre approche.
- Les `gameMenuView.setNameSkill1("-");` sont par contre incorrects. je crois pas qu'ils soient utiles, mais dans tous les cas c'est à la vue de choisir comment afficher des skills inexistants, pas au controller. Si vous vouliez p.e. afficher un png avec une crois vous verriez bien que c'est pas au controller de choisir.

```Java
List<ulb.model.inventory.Object> items = new ArrayList<>(team.getInventory().getObjects().keySet());
ulb.model.inventory.Object item = items.get(itemIndex);
```

- Renommez peut-être Object pcq c'est pas super pratique
- Violation de Demeter, vous faites effectivement `team.getInventory().getObjects().keySet().get(index)`
  - Vous pouvez appeler qu'une seule méthode sur un objet, sinon les classes sont trop dépendantes l'une de l'autre, une modifiaction d'une classe entraine plein d'autres modifs.
  - Vous devriez juste faire `team.getItemAtIndex(index)`

- `buildFallbackPlayerTeam` et `buildEnemyTeam` N'ont à nouveau rien à faire ici, c'est du modèle. C'est pas au controller de définir la team de base au cas ou il en manque une.

## BattleSystem.java

```Java
    private void applyEffects(Skill skill, Bugemon source, Bugemon target) {
        for (Effect effect : skill.getEffects()) {
            Bugemon affectedBugemon = resolveEffectTarget(effect, source, target);
            if (affectedBugemon == null) {
                continue;
            }

            affectedBugemon.applyEffect(effect);

            if (effect instanceof HealingEffect healingEffect) {
                postMessage(affectedBugemon.getName() + " heals for " + healingEffect.value() + " HP !", "green");
            } else if (effect instanceof StatModifierEffect statModifierEffect) {
                String statName = statModifierEffect.stat().name().toLowerCase();
                String change = statModifierEffect.modifier() > 0 ? "increased" : "decreased";
                postMessage(
                        affectedBugemon.getName()
                                + "'s " + statName
                                + " is " + change
                                + " by " + Math.abs(statModifierEffect.modifier())
                                + " !",
                        "blue"
                );
            } else if (effect instanceof RemoveStatusEffect) {
                postMessage(affectedBugemon.getName() + " is cured of its status effects !", "cyan");
            } else if (effect instanceof ResetMalusEffect) {
                postMessage(affectedBugemon.getName() + "'s negative status effects are reset !", "magenta");
            }
        }
    }
```

- instanceof est très mauvais, utilisez du polymorphisme.
- En dehors de ça, le fait que le modèle choisisse le texte à afficher est discutable, personnellement je n'aime pas et je doute que le prof trouve ça bien mais je pense que vous pourriez défendre ce chois), si par contre on vous demande p.e. plusieurs langues votre architecture deviendrait illisible.
  - L'idée est toujours que vous utilisez le texte pour l'affichage uniquement, rien d'autre que l'affichage n'st lié à ce texte donc c'est de la vue.
- Le fait que le modèle choisisse la couleur est pas du tout correct par contre, c'est un élément purement visuel et ne devrait jamais se trouver dans le modèle.

```Java
    private Bugemon resolveEffectTarget(Effect effect, Bugemon source, Bugemon target) {
        Target effectTarget;
        if (effect instanceof HealingEffect healingEffect) {
            effectTarget = healingEffect.target();
        } else if (effect instanceof StatModifierEffect statModifierEffect) {
            effectTarget = statModifierEffect.target();
        } else if (effect instanceof RemoveStatusEffect removeStatusEffect) {
            effectTarget = removeStatusEffect.target();
        } else if (effect instanceof ResetMalusEffect resetMalusEffect) {
            effectTarget = resetMalusEffect.target();
        } else {
            return null;
        }
```

- Ici c'est vraiment catastrophique le fait que vous ayez pas fait de polymorphisme. C'est littéralement le même nom de méthode.

```
    private void savePlayerTeam() {
        if (playerTeam == null) {
            return;
        }

        try {
            gameRepository.saveTeams(playerTeam);
        } catch (Exception e) {
            LOGGER.log(java.util.logging.Level.SEVERE, "Unable to save teams after battle.", e);
        }
    }
```

- C'est pas au modèle d'accéder au repository.

## TeamCreationView.java

```Java
        try (InputStream stream = getClass().getResourceAsStream(path)) {
            if (stream == null) {
                LOGGER.log(Level.FINE, "Image not found: {0}", path);
                return null;
            }

            return new Image(stream);
        } catch (IOException | RuntimeException e) {
            LOGGER.log(Level.FINE, "Unable to load image: " + path, e);
            return null;
        }
```

- Pq catch runtimeexception ?
- Pas ici mais vous avez encore des catch Exception génériques.

## Bugemon.java

```Java
// Stat.java
public enum Stat {
    HP, ATTACK, DEFENSE, INITIATIVE, PRECISION, DEFENSE_MAGIC, ATTACK_MAGIC
}

// Bugemon.java
        public static final int ATTACK = 0;
        public static final int DEFENSE = 1;
        public static final int ATTACK_MAGIC = 2;
        public static final int DEFENSE_MAGIC = 3;
        public static final int INITIATIVE = 4;

        private static final Map<Integer, Float> STATUS_MULTIPLIERS = Map.of(
                4, 3.0f,
                3, 2.5f,
                2, 2.0f,
                1, 1.5f,
                0, 1.0f,
                -1, 0.66f,
                -2, 0.5f,
                -3, 0.33f,
                -4, 0.25f
        );

        private final ArrayList<Integer> stats = new ArrayList<>(List.of(0, 0, 0, 0, 0));

        private int convertStatToIndex(Stat stat) {
            return switch (stat) {
                case ATTACK -> ATTACK;
                case DEFENSE -> DEFENSE;
                case ATTACK_MAGIC -> ATTACK_MAGIC;
                case DEFENSE_MAGIC -> DEFENSE_MAGIC;
                case INITIATIVE -> INITIATIVE;
                default -> throw new IllegalArgumentException("Invalid stat: " + stat);
            };
        }
```

```Java
        } else if (effect instanceof RemoveStatusEffect) {
            /* Not yet implemented */
        } else if (effect instanceof ResetMalusEffect) {
            /* Not yet implemented */
        }
```

- `JacksonMapperConfig.java` plein de TODO aussi.
- Vous avez aussi rajouté plein de todo après la remise (pour l'architecture).

- Faites idéalement un dossier séparé pour les repositories (plutôt que dans model)
- Faites attention au nommage, vos dossiers sont pour la plupart au singulier (model, domain, controller, ...) mais vous avez ensuite exceptions et repositories au pluriel.

## Tests

- Vos test ne marchent pas, vous utilisez `Team storedTeam = storedTeams.getFirst();` mais dans votre xml vous précisez la version 18 de Java qui n'a pas getFirst

## BattleController.java

```Java
            if (gameMenuView != null) {
                gameMenuView.updateMessage(toViewMessage(message));
            }
...
        if (gameMenuView != null) {
            gameMenuView.setListener(this);
            gameMenuView.setOnDialogQueueEmpty(this::unlockBattleControlsIfReady);
            refreshBattleUI();
        }
...
        if (gameMenuView != null) {
            gameMenuView.updateMessage(
                    "What should " + battleSystem.getActivePlayerBugemonName() + " do ?",
                    "black"
            );
        }
...
        List<Bugemon> bugemonsInTeam = playerTeam == null ? List.of() : playerTeam.getMembers();
        if (playerTeam == null || bugemonsInTeam.isEmpty()) {...}
...
        if (gameMenuView != null) {
            gameMenuView.updateMessage("Welcome to the arena! Let the fight begin.", "black");
        }
...
        if (gameMenuView == null) {
            return;
        }
...
    public void handleBattleEnd(boolean won) {
        battleInitialized = false;
        pendingBattleEnd = false;
        pendingLevelUpScreen = false;

        if (screenManager != null) {
            screenManager.menuHandler(ScreenManager.MenuState.END_BATTLE);
        }
    }
```

- Avoir des checks `!= null` partout n'est pas du tout signe d'un code robuste. Si je prends l'exemple au dessus, si votre BattleController n'a pas de vue, il a pas de raison d'exister ou de pouvoir appeler des méthodes qui utilisent la vue, si il appelle une de ces méthodes c'est probablement qu'il y a une erreur dans votre code.
- Il y a un principe en Génie logiciel qui est le "fail fast" : Si jamais il y a une erreur, vous voulez la détecter le plus rapidement possible plutôt que de laisser votre code tourner et avoir des problèmes plus tard.
  - Si jamais il y a une erreur grave faites crash votre appli et au moins vous saurez d'où vient le problème plutôt que de cacjer le problème et avoir une appli qui ne crash pas mais qui n'est plus fonctionnelle de toute façon.
- Si je prends le dernier exemple c'est flagrant si un combat se finit mais que pour une raison inconnue screenManager est null, alors vous restez dans l'écran et peut-être que ca va crash parce que vous voudrez chercher un bugémon mort ou peut-être que vous serez bloqués et obligés de fermer l'appli.
- Pour `List<Bugemon> bugemonsInTeam = playerTeam == null ? List.of() : playerTeam.getMembers();` c'est aussi nul, vous faites un check si playerTeam est null si oui vous donez une liste vide ensuite vous recheckez si playerTeam est null est vous resgardez si la liste est vide.

```Java
    /**
     * Persists all current teams to the JSON repository.
     *
     * <p>Displays an error status message if a {@link TeamPersistenceException} occurs.</p>
     *
     * @return {@code true} if saving succeeded; {@code false} if an error occurred
     */
    private boolean saveTeams() {
        try {
            teamJsonRepository.saveTeams(new ArrayList<>(teamManagement.getTeams()));
            return false;
        } catch (TeamPersistenceException e) {
            view.refreshStatus("Cannot save teams: " + e.getMessage());
            return true;
        }
    }
```

- Commentaire inversé

## Qualité du code /45 -> 6/10

- Architecture MVC 5.5/10
  - La vue est bien
  - Modèles sont déjà bien mieux, par contre faites gaffe, si ça touche à l'affichage c'est de la vue pas du  modèle
  - Controllers qui font parfois encore du modèle
- Orienté Objet (encapsulation, responsabilités, ...) 6/10
  - Quelques classes gigantesques (BattleController / BattleSystem)
- Qualité du code (exceptions, noms de variables, ) 4/10
  - Gestion d'exceptions pour la plupart toujours mauvaise
  - Code inutilisé
  - Check partout si objets null
- Commentaires (pertinence, documentation, abondance) 3/5
  - Documentez bien toutes les méthodes / classes qui ne sont pas triviales
  - Certains # dans le commentaires n'existent plus (pas mis à jour)
  - Commentaires pas toujours corrects
- Tests 8/10
  - Ils passent pas, prochaine fois c'est 0 sinon ils sont bien

## Méthodologie /20 -> 7.5/10

- Application XP (temps pris, réévaluation des histoires, démo correcte, discussion avec le client, ...) (8)/10
- Organisation du travail 7/10

## Total 13.5/20
