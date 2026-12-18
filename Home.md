Welcome to the Space-Invaders- wiki!

***

This project is a Python-based recreation of the classic Space Invaders arcade game, developed using the Pygame library.




Eliyah:

Here is my documentation of the MysteryShip feature, whilst the wider game covers the player ship, the alien formation, obstacles and the main game loop, my part focused on adding the mystery ship and adding it into the game so it spawns, moves, gets hit and resets accordingly.

Main functions

(alien.py) Spawning + Movement - Graphics/mystery.png starts at y = 40 along the top lane and picks either the left edge ( x = 0 , speed 3 ) or right edge (screen_width - width, speed -3 ). Each frame update() moves it across and initiates self.kill() once it goes past right or left edge.

(main.py) Timing + Main loop - MysteryShip timer event triggers every 4000-8000 milliseconds (4-8 seconds) whilst game.run is active, spawning a new ship and setting the random timer interval. It updates and draws during the main loop alongside the rest of the game.

(game.py) Collisions + Reset - create_mystery_ship() puts a new MysteryShip into self.mystery_ship_group (a GroupSingle group), which only keeps one ship at a time so a new spawn takes that slot. While the game's running, check_for_collisions() checks if my laser hits it. When pygame.sprite.spritecollide(..., True) goes off it takes the ship out, and laser_sprite.kill() kills the laser so it doesn't keep going up into obstacles or aliens. When I restart, reset() runs self.mystery_ship_group.empty() so the group is clear for a fresh game.

Some testing and checks

Edge spawns and exit: We checked that the ship starts on either side at y = 40, crosses neatly at the top of the screen and removed itself cleanly with self.kill() when missed.
Laser hits and restarts: We tested shooting the mystery ship so the ship and laser disappeared and then restarted the game to confirm no old mystery ship stayed on screen.
Asset path check: We checked that Graphics/mystery.png matched the folder casing in the project so the image loading didn't fail across the operating system.