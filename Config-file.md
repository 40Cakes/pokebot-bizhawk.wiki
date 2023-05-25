# 🚧 This page is a work in progress, sit tight 🚧

In the `pokebot-bizhawk` folder, you will find a `config.yml` file, open and edit this file to change the behaviour of the bot.

TODO:
- Add images for each `bot_mode`

### `bot_mode`
(copy and paste exactly)

#### `Bunny Hop` 
Start the bot while on the acro bike - player will bunny hop on the spot (useful for saving steps in Safari Zone).

#### `Run/Surf between coords`
Run between 2 different x,y coords (set coord1 and coord2 fields in config.yml) (you can use `view_coords.lua` Bizhawk script in `pokebot-bizhawk` to display your current coords on-screen).

#### `Run/Surf until obstructed` 
The bot will run back and forth in the directions specified in `obstructed_dir`, until it bonks into a wall (note `Up`, `Down`, `Left`, `Right` are case sensitive).

#### `Fishing`
Must have a fishing rod registered, start the bot with the trainer facing water.

#### `Starters` 
Starter soft resets, choose a `starter_pokemon` in the config below, place the trainer facing the bag on the ground and SAVE before starting the bot.
For starters, the script will stop once a shiny is encountered.

NOTE: Emerald RNG is busted, the bot will track and attempt to avoid hitting duplicate frame IDs. If you notice that the bot is waiting for a long time before selecting a starter, that means it is waiting for a unique frame, in this case you should restart your save file or save edit your trainer ID.
 
#### `Rayquaza`
Start the bot with the trainer facing Rayquaza, it will run in and out of the room and kill the script once a shiny is spotted.

#### `Groudon`
Start the bot with the trainer on the platform in front of Groudon, it will run in and out of the room and kill the script once a shiny is spotted.

#### `Kyogre`
Start the bot with the trainer on the platform in front of Kyogre, it will run in and out of the room and kill the script once a shiny is spotted.

#### `Southern Island`
Start the bot with the trainer facing the sphere on Southern Island (catch Latios/Latias, whichever wasn't the roamer on your save file).

#### `Manual Mode`
! NOTE: currently bugged ! don't use this, the Lua script does not allow manual input at the moment...
This mode is meant to track your encounters and stats without providing any input so you can play manually.

#### `Sweet Scent`
Uses sweet scent to trigger an encounter if the first Pokemon in your party knows the move (untested for some time, this method may currently be broken).