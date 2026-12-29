# NESDev Compo 2026 project

(official title to be defined)

## Intro to log and the project

This log will be used to document the various phases of the development. The project will be public on github (https://github.com/kamaleon70/nesdev_compo_2026) under mit license

Code, graphics and audio/music will be developed by humans... a programmer, a graphics artist and a music artist

The game is developed using NesFab tool (https://pubby.games/nesfab.html)

The game is developed using the limitations provided by NESDev Compo 2026 itch.io jam (https://itch.io/jam/nesdev-compo-2026)

The mapper used will be ANROM and will start using the scrolling_8way example provided on NesFab github (https://github.com/pubby/nesfab/tree/master/examples/scrolling_8_way).

For now the game has not yet a story or precise rules. We want only to have an RPG with scrolling in 8 directions, top down view and turn based combat. The rest will be decided later.

The credits for all the tools and other stuff used for the project will be provided in a dedicated file.

## First phase - 8WayScrolling Example from NesFab github

I have for now just added the original 8way scrolling file (https://github.com/pubby/nesfab/tree/master/examples/scrolling_8_way) from NesFab github project. Also added a task.json to quickly compile and run on mesen (the folders used for Mesen and compile are specific to my environment). As said this will be the base of all the next steps to develop the RPG game for the NESDev Compo 2026.

### Changed the mapfab project with placeholders

First background graphics created by the pixel art designer, and updated the title of the page (still placeholder so far).

### Added placeholder sprite with animation

A placeholder sprite for the player has been added (with moving animation) in the center of the screen. The player uses a metasprite 2x2 sprite tiles and there are 3 animation frames.
The sprite comes from Kenney Assets (https://kenney-assets.itch.io/1-bit-platformer-pack)

### Added movement of the player sprite and collisions

Added movement, collisions and dead zone, based on the example platformer (https://github.com/pubby/nesfab/tree/master/examples/platformer)

### Added new sprite for the player and hidden last column

Added new sprites for the player and the last column on the right has been hidden to reduce artifacts using some sprites.