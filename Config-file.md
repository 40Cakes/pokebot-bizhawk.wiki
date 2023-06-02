In the `pokebot-bizhawk` folder, you will find a `config.yml` file, open and edit this file to change the behaviour of the bot.

## bot_mode

Set `bot_mode` to any of the following strings, make sure to read exactly where you need to place your trainer for each mode.

***

### `Move between coords` and `Move until obstructed`

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/move.png" width="400" />

`Move between coords` - Run between 2 different x,y coords. Set `pos1` and `pos2` in the `coords` field below `bot_mode` to specify the two positions it should run between.
(You can use `view_coords.lua` Bizhawk script in `pokebot-bizhawk` to display your current coords on-screen).

`Move until obstructed` - The bot will run back and forth either Up/Down or Left/Right specified by either `Horizontal` or `Vertical` in the `direction` option.

***

### `Bunny Hop`

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/acro.png" width="400" />

`Bunny Hop` - Start the bot while on the acro bike - player will bunny hop on the spot (useful for saving steps in Safari Zone).

***

### `Fishing`

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/fishing.png" width="400" />

`Fishing` - Must have a fishing rod registered, start the bot with the trainer facing water.

***

### `Starters`

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/starters.png" width="400" />

`Starters` - Starter soft resets, choose a `starter_pokemon` in the config below, place the trainer facing the bag on the ground and SAVE before starting the bot.
For starters, the script will stop once a shiny is encountered.

_NOTE: Emerald's RNG seed, used for generating random Pokemon, is always the same. The bot will attempt to avoid hitting duplicate frames to lessen the odds of getting identical starters each reset. The increasing delay between picking starters is a result of this choice. You should restart your save file or save edit your trainer ID occasionally to reset the delay and get a new set of possible frames._

***

### `Rayquaza`

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/rayquaza.png" width="400" />

`Rayquaza` - Start the bot with the trainer facing Rayquaza, it will run in and out of the room and kill the script once a shiny is spotted.

***

### `Groudon`

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/groudon.png" width="400" />

`Groudon` - Start the bot with the trainer on the platform in front of Groudon, it will run in and out of the room and kill the script once a shiny is spotted.

***

### `Kyogre`

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/kyogre.png" width="400" />

`Kyogre` - Start the bot with the trainer on the platform in front of Kyogre, it will run in and out of the room and kill the script once a shiny is spotted.

***

### `Southern Island`

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/latis.png" width="400" />

`Southern Island` - Start the bot with the trainer facing the sphere on Southern Island.

***

### `Mew`

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/mew.png" width="400" />

`Mew` - Start the bot on Faraway Island, in front of the entrance to the grassy area with Mew.

***

### `Sweet Scent`

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/sweet_scent.png" width="400" />

`Sweet Scent` - Uses sweet scent to trigger an encounter if the first Pokemon in your party knows the move 

_NOTE: This mode has been untested for some time. It may currently be broken._

***

## Wild Battles
`manual_catch` - set **true** or **false**

When your desired Pokemon is encountered, the script will pause, allowing you to catch the Pokemon yourself.

`use_spore` - set **true** or **false**

The bot will attempt to use the move Spore before throwing Pokeballs. If your lead Pokemon doesn't have the move, this option will do nothing.

`catch` - list

Desired traits for the type of Pokemon you want to catch. You can add any number of options to the list at a time. Possible options are:
* shinies (The bot will catch Shiny Pokemon)
* perfect_ivs (The bot will catch Pokemon with 31 in all IVs)
* good_ivs (The bot will catch Pokemon with 25 or more in each IV)
* all (The bot will catch every Pokemon encountered)

`battle_others` - set **true** or **false**

If set to true, the bot will attempt to KO any Pokemon that it chooses not to catch by the rules set above.

`pokeball_priority` - list

The order in which Pokeballs should be used, starting by highest priority. The bot will attempt to use the first item in the list, trying the next item down until it eventually finds a ball it can use or runs out of choices. Possible options are:
* poke_ball
* great_ball
* ultra_ball
* premier_ball
* dive_ball
* luxury_ball
* nest_ball
* net_ball
* repeat_ball
* safari_ball
* timer_ball
* master_ball

`pokeball_override` - dictionary

Per-species preferences for Pokeballs that the bot should use. Follows the same rules as `pokeball_override`, but takes priority over those rules.

Create a dictionary in the format of the example below to add new rules to this option.
```
pokeball_override:
  Abra:
  - ultra_ball
  - great_ball
  Marill:
  - net_ball
```

## Pickup
`pickup` - set **true** or **false**

If set to true, the bot will assume it has Pokemon with the ability [Pickup](https://bulbapedia.bulbagarden.net/wiki/Pickup_(Ability)) in the party. At the end of each battle, it will check the party data to see if there are any Pickup Pokemon with held items it can collect and place in the Bag.

`pickup_threshold` - between **1** and **6**

The number of Pickup Pokemon that should have held items before it will collect them from the party menu after a battle.

`cycle_lead_pokemon` - set **true** or **false**

Whether the bot should switch the lead Pokemon with another party member once it either faints or depletes all of its PP.

## Logging
`encounter_log_limit` - int

The maximum number of wild encounters the logger should keep on record.

`log` - list

The types of encounters the logger should keep records of.


## Preferences

`control_map` - dictionary

The inputs corresponding to each button on BizHawk. Default values are as follows:
```
control_map:
  a: x
  b: z
  l: w
  r: e
  up: up
  down: down
  right: right
  left: left
  select: space
  start: enter
  emu_screenshot: f12
  emu_reset_combo:
  - ctrl
  - r
```

`banned_moves` - list

The capitalized list of all moves that the bot should avoid using when battling wild Pokemon. The default list contains a list of moves that either waste a number of turns, deal an inconsistent amount of damage, or prematurely end the battle.