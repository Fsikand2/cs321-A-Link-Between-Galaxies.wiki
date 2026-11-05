<img width="1700" height="2200" alt="Note Oct 20, 2026-1" src="https://github.com/user-attachments/assets/ab141ec2-e191-4f03-949c-88dbda09a7b0" />
<img width="1700" height="2200" alt="Note Oct 20, 2026-2" src="https://github.com/user-attachments/assets/579811e6-8f66-4789-b696-6327f8efb30b" />
<img width="1700" height="2200" alt="Note Oct 20, 2026-3" src="https://github.com/user-attachments/assets/e42c358d-8771-4354-ad61-c3a844703b6b" />
<img width="1700" height="2200" alt="Note Oct 20, 2026-4" src="https://github.com/user-attachments/assets/ae0d2fd4-7dc4-440d-9666-a3a8afdbb876" />




## Revised Use Case Diagram Sprint 1

<img width="915" height="521" alt="image" src="https://github.com/user-attachments/assets/a1c60567-4e52-4241-9d67-c7cc2b2ee59b" />


Our Sprint 1 implementation focuses on the movement and key-collection portion of [F1: Explore a Planet and Unlock a Dungeon Route](https://github.com/Fsikand2/cs321-A-Link-Between-Galaxies/issues/1).

The revised diagram shows the Player interacting with the current game through five actions: starting a session, moving around the map, picking up keys, returning to the menu, and quitting the game.

Compared with the original design, this revision narrows the scope to the functionality available in the current build. Players can explore the map and collect keys, but there are no usable gates where those keys can be spent. The second room that allowed the player to teleport to the ship was rolled back and is not included in the current MVP.

Movement relates to [user story #14](https://github.com/Fsikand2/cs321-A-Link-Between-Galaxies/issues/14) and [map navigation story #20](https://github.com/Fsikand2/cs321-A-Link-Between-Galaxies/issues/20). Key collection and feedback relate to [user story #10](https://github.com/Fsikand2/cs321-A-Link-Between-Galaxies/issues/10). The gate-unlocking behavior described in [user story #2](https://github.com/Fsikand2/cs321-A-Link-Between-Galaxies/issues/2) remains future work.



## Sprint 1 Challenges and Design Decisions

### Room rendering

We encountered problems rendering the room during development. Samay Naveen and Logan Mann handled the Godot implementation and testing and addressed those problems.

### Keeping the sprint scope manageable

The GTA advised us to focus on a working UI and basic movement features so the player could move around. We prioritized the playable map, player movement, and key pickup. We rolled back the second room that allowed teleportation to the ship, and usable gates are not implemented in the current build.

### Keeping the documentation consistent with the game

Our original storyboards describe a larger gameplay sequence involving collecting a key and unlocking a dungeon route. The current MVP implements movement and key collection only. We have documented the difference so planned gate unlocking and ship travel are not presented as completed functionality.

### Team coordination

Sully Deghdegh served as the team leader for Deliverable 03. Samay Naveen and Logan Mann coordinated the Godot implementation and testing. Emmie Tran, Farhan Sikandar, and Sully worked on the team document and GitHub Wiki updates.









## Implementation Summary

Our MVP uses Godot 4 and GDScript. The following files support the current map movement, key collection, and user interface; configuration files and framework-generated files are omitted.

| Source file | Purpose |
| --- | --- |
| `scenes/home_menu.tscn` | Defines the home-menu layout, including the Play, Load, and Quit buttons; Load is currently an inactive placeholder. |
| `scripts/main_menu.gd` | Opens the playable map when Play is selected and exits the application when Quit is selected. |
| `scenes/testworld.tscn` | Assembles the map’s Terrain and Decoration layers and places the player in the world. |
| `scripts/demo_world.gd` | Creates the key counter and controls hint, constrains the playable area, and handles returning to the menu. |
| `scenes/player.tscn` | Defines the player’s body, collision shape, animated sprite, camera, and interaction audio. |
| `scripts/player.gd` | Handles player movement, facing, animation, key pickup, and audio feedback for the current gameplay. |
| `assets/tile_sets/new_tile_set.tres` | Defines map tiles, collision shapes, and the tile metadata used to identify key pickups. |

The current playable build supports moving around the map and picking up keys. Gate unlocking and the second room’s ship teleportation are not available.