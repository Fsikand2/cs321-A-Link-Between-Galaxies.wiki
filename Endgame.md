# Endgame

This page records how *A Link Between Galaxies* changed during development, the technologies we used, and who built each part of the game.

---

## Change Log

| When identified | What changed | Type | How we accommodated it |
| --- | --- | --- | --- |
| Oct 9–19 (Deliverable 00) → Nov 2 | **Engine selection.** The README listed Godot, Unreal Engine, and Roblox Studio as options. We chose **Godot 4 with GDScript**. | Architecture | Logan created the initial Godot project on Nov 2. On Nov 4, Farhan added a `.gdignore` so Godot 4 would skip the legacy Godot 3 GitHub add-on that broke the import. |
| Nov 5 (Sprint 1, GTA advice) | **Sprint 1 scope reduced.** The GTA advised us to focus on a working UI and basic movement. We removed the second room/outpost that teleported the player to the ship, and usable gates were postponed. | Requirements | Samay removed `outpost.tscn` and the travel code in *Simplify MVP to original map with HUD and menu return* (`6273193`). We replaced the use case diagram with the **Revised Use Case Diagram for Sprint 1** and documented the scope gap so that unbuilt features were not presented as complete. |
| Nov 5 → Nov 14 | **Controls changed from the storyboards.** The storyboards proposed WASD or arrow keys with **E** to interact. The build uses arrow keys, **X** to interact, **Z** to attack, and **Tab** to open the inventory. | Design | Logan rebound the controls in *Multiple Changes and Additions* (`e2dcc5d`). The in-game controls text and hints were updated to match, and Tab was added on Dec 2. |
| Nov 13–14 | **Save and Load added.** The Sprint 1 home menu's *Load* button was an inactive placeholder. Saving became a requirement and is now tracked as **F5: Save and continue progress** (#30). | Requirements / Architecture | We added a `SaveGame` **autoload singleton** (`save_game.gd`) that writes `user://save.json`. Logan wrote the first version and Samay completed validation, Escape and window-close saving, and the Load button state. On Dec 2, Samay extended it to save dungeon progress (#64). |
| Nov 14 → Dec 2 | **The puzzle design changed three times:** (1) a floor button and a second door type → (2) a physics crate and pressure-plate puzzle → (3) moving crates requires the **Power Glove**. Tracked as **F6: Solve dungeon puzzles** (#31). | Design | The button logic (Emmie, PR #24) was replaced by `moveable_object.gd` (RigidBody2D) and `pressure_plate.gd`, which emits a `pressed_changed` signal to the plate door (Logan, Dec 1). The glove requirement followed on Dec 2 (#63). Emmie added objective and hint text that walks the player through each step. |
| Nov 14 | **Combat built earlier than planned.** F2 (*Fight enemies and survive encounters*) started in Sprint 2 with slimes, projectiles, health bars, and a death screen. | Requirements | Logan added slimes and projectiles, Farhan added health bars (PR #26), and Sully added the death screen. |
| Dec 1 | **Inventory and items reworked.** F4 (*View and equip collected items*) required items as data rather than tile metadata. | Architecture | Items became Godot **`Resource`** files (`Item` class: `Sword.tres`, `FireWand.tres`, `glove.tres`, `key.tres`, `health_bottle.tres`, `magic_bottle.tres`) held by an `Inventory` **autoload singleton**. Logan generalized slimes to use swappable `SpriteFrames` variants (green and blue). |
| Dec 2 (playtesting bugs) | **Gameplay fixes from testing:** reaching the dungeon entrance showed *Game Over* (#27). No weapon was equipped at start (#53). Magic never refilled, so the Fire Wand stopped working permanently (#54). Inventory items carried into a new game (#28). | Requirements / Design | Emmie added a *Level Complete* screen and started new games with the sword equipped. Logan added health and magic bottles plus slime item drops (#61, #62). Samay fixed inventory reset and saving (#28), added slime recovery, reset sword damage to 1, and removed slime kill bonuses for balance. |
| Dec 2 | **Player guidance added** after feedback that it was unclear what to do next (F1 feedback). | Design | Emmie added on-screen messages (*Key collected!*, *Door unlocked!*, *A key is required.*), context hints near objects, an objective tracker, and keyboard inventory navigation (PRs #55, #57, #58). |
| Dec 2 | **Story intro added.** An animated "Wayfarer" prologue now plays when a New Game starts. | Design | Farhan built `intro.tscn` and `intro.gd` from licensed Frakassets art (CC BY 4.0) and credited it in `CREDITS.txt` and the README. |
| End of project | **F3 deferred.** *Upgrade the ship and unlock another planet* (#7) was not implemented. The game ends at the first planet's dungeon entrance. | Requirements | We kept the scope to one complete planet loop: explore, fight, solve the puzzle, and unlock the dungeon. F3 remains open as future work. |

---

## Technology Used

| Area | What we used |
| --- | --- |
| **Engine / platform** | Godot 4 (the project started on 4.6 and was later opened in 4.7), 2D, *Forward Plus* renderer, 1280×720 viewport. Exported for desktop. |
| **Language** | GDScript |
| **Version control & process** | Git and GitHub: issues labeled as feature (F1–F6), user story, task, and bug, with `status:` labels; feature branches; pull requests reviewed before merging into `main`; and this GitHub Wiki for documentation. |
| **Art & audio** | *Cosmic Lilac* tile set by PetriCake Games; ship and planet art by Frakassets (CC BY 4.0); MP3 sound effects and background music. |

**Design patterns and Godot techniques**

- **Scene composition.** Each game object is a reusable scene (`player.tscn`, `slime_green.tscn`, `projectile.tscn`, `pressure_plate.tscn`, `moveable_object.tscn`, `item_drop.tscn`) placed into the `testworld.tscn` level.
- **Singleton (autoload).** The `SaveGame` and `Inventory` autoloads hold state that has to survive scene changes.
- **Observer (signals).** `player.keys_changed`, `slime.died`, and `pressure_plate.pressed_changed` notify the HUD, the reward chest, and the plate door without coupling those objects directly.
- **Data-driven resources.** Items are `Item` resources (`.tres`), and slime appearances are swappable `SpriteFrames` resources.
- **Groups as tags.** The `player`, `pushable`, `pressure_plates`, and `saved_item_drops` groups let scripts find and save objects without fixed node paths.
- **Tile metadata and collisions.** The tile set marks walls and key pickups, and `DungeonTiles` (a `TileMapLayer` subclass) handles door tiles.
- **Persistence.** Game state is serialized to JSON in `user://save.json` and validated on load.

---

## Contributions and Design Decisions

### How the work was distributed

Each feature (F1–F6) was split into user stories and tasks in GitHub Issues, and each member took one or more pieces. Logan and Samay coordinated the Godot implementation and testing. Emmie, Farhan, and Sully worked on the team documents and this wiki. Sully led Deliverable 03. In Sprint 2, everyone also took gameplay tasks: work happened on feature branches and was merged by pull request.

### Who built each piece

Percentages are each member's share of the lines in that piece's source files on `main` (from `git blame`, rounded to the nearest 5%), checked against commit history. Pieces built by one person are listed at 100%.

| Piece | Design documents | Source code | Contribution |
| --- | --- | --- | --- |
| **Map, player movement & collisions** (F1, #14, #15, #19, #20) | [Full Storyboard for Feature 1](Full-Storyboard-for-Feature-1): *Movement Around Dungeon* (Logan) and *Explore a planet* (Samay); [Design Diagrams](Design-Diagrams) (Logan) | `scenes/testworld.tscn`, `scenes/player.tscn`, `scripts/player.gd` (movement), `scripts/dungeon_tiles.gd`, `assets/tile_sets/new_tile_set.tres` | Logan 90%, Samay 10% |
| **Home menu & HUD** | Revised Use Case Diagram, Sprint 1 | `scenes/home_menu.tscn`, `scripts/main_menu.gd`, `scripts/demo_world.gd` (HUD, key counter, menu return) | Logan 60%, Samay 40% |
| **Keys, locked doors & dungeon entrance** (#2, #3, #4, #10, #11) | Storyboard *Use a Collected Key to Reach the Dungeon Entrance* (Farhan) | `scripts/player.gd` (key pickup and door checks), `scripts/dungeon_tiles.gd` | Logan 95%, Samay 5% |
| **Save & Load** (F5, #45–#48, #64) | Use case: *start a session / return to menu* | `scripts/save_game.gd`, `scripts/main_menu.gd` | Samay 70%, Logan 25%, Emmie 5% |
| **Combat: slimes, sword, Fire Wand & magic** (F2, #32–#38) | F2 user stories #32 and #36 | `scripts/slime_green.gd`, `scripts/projectile.gd`, `scenes/slime_green.tscn`, `scenes/projectile.tscn`, `sprite_variants/*.tres` (excluding health bars) | Logan 90%, Samay 10% |
| **Player & slime health bars** (#35) | F2 user story #32 | `scripts/player.gd`, `scripts/slime_green.gd`, `scenes/slime_green.tscn` (health bar parts) | Farhan 100% |
| **Death / Game Over screen** (#35) | F2 user story #32 | `scenes/player.tscn`, `scripts/player.gd` (death screen) | Sully 100% |
| **Inventory, items & item drops** (F4, #41–#44, #60–#62) | Keyboard Inventory class and state diagrams (Emmie) | `scripts/inventory.gd`, `scripts/Items.gd`, `scripts/inventory_menu.gd`, `scripts/item_slot.gd`, `scripts/item_drop.gd`, `scenes/ItemSlot.tscn`, `scenes/item_drop.tscn`, `assets/items/*.tres` | Logan 55%, Emmie 30%, Samay 15% |
| **Crate & pressure-plate puzzle** (F6, #49–#51, #63) | Pressure-Plate Puzzle sequence diagram (Emmie) | `scripts/moveable_object.gd`, `scripts/pressure_plate.gd`, `scenes/moveable_object.tscn`, `scenes/pressure_plate.tscn` | Logan 70%, Emmie 30% |
| **Player feedback: hints, messages, Level Complete & objective tracker** (#12, #27, #56, #59) | Player Feedback flowchart and Objective Tracker state diagram (Emmie) | `scripts/player.gd` (`_update_hint`, `_hint_text`, messages), `scripts/demo_world.gd` (`_update_objective`) | Emmie 100% |
| **Wayfarer intro prologue** | — | `scenes/intro.tscn`, `scripts/intro.gd`, `assets/intro/`, `CREDITS.txt` | Farhan 100% |
| **Documentation** (README, wiki, storyboards) | — | `README.md`, GitHub Wiki | README: Farhan. Wiki: Emmie, Farhan, and Sully. Storyboards: Logan, Farhan, and Samay. |

### Key design decisions

- **One complete planet instead of several partial ones.** Following GTA advice, we cut the ship-travel room and deferred F3. This let us finish a full loop of exploring, fighting, solving the puzzle, and unlocking the dungeon.
- **Autoload singletons for saved state.** Save data and the inventory must survive scene changes such as menu → game → menu, so they live in autoloads instead of the level scene.
- **Items as resources.** Defining items as `.tres` resources meant new items (glove, bottles) could be added without changing inventory code.
- **Physics-based puzzle.** A RigidBody2D crate on an Area2D plate replaced the simpler button. It made the puzzle feel more physical, and the Power Glove ties the puzzle to the inventory.
- **Guide the player in the game.** Playtesting showed players did not know what to do next, so we added the objective tracker, hints, and messages instead of relying on the README.
