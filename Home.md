Welcome to the Space Invaders wiki!



This project is a Python/Pygame recreation of Space Invaders for COM4008 Programming Concepts (CW1).
Repo: https://github.com/Neural-Void/Space-Invaders-.git

Team Allocation

Nabin - Player (spaceship, continuous shooting, lives, player laser collisions)

Liban - Aliens (three alien types, speed increase)

Manoj - Barriers (barriers that diminish when hit by player or alien lasers)

Eliyah - (Additional team member) MysteryShip bonus feature (`alien.py`) and integration into game.py and main.py





MysteryShip Design & Decisions (22526154)

- Kept MysteryShip in alien.py as its own Pygame Sprite subclass so loading the image, moving across the screen, and removing it off screen stay self contained instead of crowding main.py or group's files.
- Placed the spawn at y = 40 so it flies across the clear lane above the main alien formation.
- Used pygame.sprite.GroupSingle() - (a new spawn takes/replaces that slot) - (`self.mystery_ship_group`) in game.py so only one mystery ship is active at a time.

Implementation

(alien.py) - MysteryShip.__init__ loads Graphics/mystery.png (capital `G` to match the repo folder) and picks either the left edge (`x = self.offset/2`, `speed = 3`) or right edge (`x = self.screen_width + self.offset - width`, `speed = -3`) at y = 40. update() shifts rect.x by self.speed and calls self.kill() once past either edge.

(main.py) - MYSTERYSHIP = pygame.USEREVENT + 1 starts on a random 4000–8000 ms timer (4 - 8 seconds). When event.type == MYSTERYSHIP and game.run, it calls game.create_mystery_ship() and resets the timer inside the if block. Updates and draws game.mystery_ship_group in the main loop.

(game.py) - create_mystery_ship() adds a MysteryShip to self.mystery_ship_group. check_for_collisions() checks pygame.sprite.spritecollide(laser_sprite, self.mystery_ship_group, True) and calls laser_sprite.kill() so the laser doesn't keep travelling upward into shields or aliens. `reset()` empties self.mystery_ship_group so no ship carries over into a new round.

Issues, fixes and testing

Issue 2 - MysteryShip: kill() - Checked left/right edge spawns at y = 40 ('speed = 3' / '-3' ) and confirmed ships are removed via self.kill() past screen bounds so they do not sit off screen or update unnecessarily.

Issue 3 - Laser hit and game reset - Confirmed player laser collision removes both the mystery ship and the laser and `reset()` clears any active ship on restart.

Issue 4 - Asset path checking for mystery.png across all - Checked Graphics/mystery.png casing against the repository folder to avoid case sensitive file-not-found errors.

Issue 5 - Spelling error Mystery and indent - Fixed self.myster_ship_group typo to self.mystery_ship_group in game.py (`__init__', 'create_mystery_ship'(), 'check_for_collisions'(), 'reset'()') to prevent an AttributeError against main.py. Fixed the MYSTERYSHIP timer reset indent inside the if block in main.py. Cross checked every collision, reset, update, and draw point and confirmed no AttributeError.

Limitations & Evidence

- Manual playtesting only (no formal commit history, edits all made throughout but documented too late)
- MysteryShip commits (18 Dec 2026, eliyahshah6-ops):
  - alien.py: a85fda
  - main.py: 49dd85
  - game.py: 885c4ad
Follow up commit: MysteryShip notes, group name fix, and checks