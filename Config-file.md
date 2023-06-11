In the `pokebot-bizhawk` folder, you will find a `config.yml` file, open and edit this file to change the behaviour of the bot.

## bot_mode

Set `bot_mode` to any of the following strings, make sure to read exactly where you need to place your trainer for each mode.

_NOTE: Emerald's RNG seed for generating random Pokemon is always the same. For encounters that use soft resets, the bot will attempt to avoid hitting duplicate frames to lessen the odds of getting identical Pokemon. This choice causes reset encounters on the same save file to take progressively longer, so it's recommended that for the `Starters` bot mode, you should occasionally start a new save file to reset this delay._

### Random Encounters
<details>
<summary>Spin (default)</summary>

`Spin` - Start the bot anywhere, and it will mash random directions to spin on the same tile (useful for Safari Zone and repel tricking as it doesn't use steps!)

</details>

<details>
<summary>'Move between coords' and 'Move until obstructed'</summary>
<br>
<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/move.png" width="400" />

`Move between coords` - Run between 2 different x,y coords. Set `pos1` and `pos2` in the `coords` field below `bot_mode` to specify the two positions it should run between.
(You can use `view_coords.lua` Bizhawk script in `pokebot-bizhawk` to display your current coords on-screen).

`Move until obstructed` - The bot will run back and forth either Up/Down or Left/Right specified by either `Horizontal` or `Vertical` in the `direction` option.

</details>

<details>
<summary>Bunny hop</summary>
<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/acro.png" width="400" />

`Bunny Hop` - Start the bot while on the acro bike - player will bunny hop on the spot (useful for saving steps in Safari Zone).

</details>

<details>
<summary>Sweet Scent</summary>

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/sweet_scent.png" width="400" />

`Sweet Scent` - Uses sweet scent to trigger an encounter if the first Pokemon in your party knows the move 

_NOTE: This mode has been untested for some time. It may currently be broken._

</details>

<details>
<summary>Fishing</summary>

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/fishing.png" width="400" />

`Fishing` - Must have a fishing rod registered, start the bot with the trainer facing water.

_NOTE: This mode has been untested for some time. It may currently be broken._

</details>

### Gift Pokemon
<details>
<summary>Starters</summary>

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/starters.png" width="400" />

`Starters` - Choose a `starter` in the config file, and place the trainer facing Birch's bag and SAVE before starting the bot. The script will pick a starter and soft reset until a shiny is received.

</details>

<details>
<summary>Johto Starters</summary>

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/johto.png" width="400" />

`Johto Starters` - Choose a `johto_starter` in the config file, then place the trainer facing the desired Pokeball in Birch's lab and SAVE before starting the bot. The script will soft reset until a shiny starter is received.

</details>

<details>
<summary>Castform</summary>

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/castform.png" width="400" />

`Castform` - Castform soft resets. Place the trainer facing the scientist in the Weather Institute and SAVE before starting the bot. The script will stop once a shiny Castform is received.

</details>

<details>
<summary>Fossil</summary>

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/fossil.png" width="400" />

`Fossil` - Choose a `fossil` in the config file, then place the trainer facing the Fossil Scientist in Devon after handing over the fossil and re-entering the room. Make sure to SAVE before starting the bot. The script will stop once a shiny fossil is received.

</details>

### Static Pokemon
<details>
<summary>Groudon, Kyogre and Rayquaza</summary>

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/groudon.png" width="400" />

`Groudon` - Start the bot with the trainer on the platform in front of Groudon, it will run in and out of the room and kill the script once a shiny is spotted.

***

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/kyogre.png" width="400" />

`Kyogre` - Start the bot with the trainer on the platform in front of Kyogre, it will run in and out of the room and kill the script once a shiny is spotted.

***

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/rayquaza.png" width="400" />

`Rayquaza` - Start the bot with the trainer facing Rayquaza, it will run in and out of the room and kill the script once a shiny is spotted.

</details>

<details>
<summary>Southern Island</summary>

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/latis.png" width="400" />

`Southern Island` - Start the bot with the trainer facing the sphere on Southern Island.

</details>

<details>
<summary>Regi Trio</summary>

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/regi.png" width="400" />

`Regi Trio` - Start the bot facing the target Regi in Ancient Tomb, Island Cave or Desert Ruins after saving. The bot will continually battle, flee, and re-enter the room until a shiny is encountered.

</details>

<details>
<summary>Mew</summary>

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/mew.png" width="400" />

`Mew` - Start the bot on Faraway Island, in front of the entrance to the grassy area with Mew.

</details>

<details>
<summary>'Deoxys resets' and 'Deoxys runaways'</summary>

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/deoxys.png" width="400" />

For both bot modes, start the bot in front of the triangle on Birth Island. If the puzzle is solved already and the last save is on the tile in front of the red triangle in its final position, set `deoxys_puzzle_solved` to **true** in the config file. In `Deoxys resets`, the bot will attempt to complete the puzzle and save before the encounter before starting resets.

`Deoxys resets` - The bot will encounter Deoxys and soft reset if not shiny.

`Deoxys runaways` - The bot will attempt to complete the triangle puzzle and encounter Deoxys, flee, and re-enter Birth Island. This mode uses many precise inputs, so it's recommended that you don't use it while playing on increased speeds. If the bot makes a mistake during the puzzle, it will soft reset.

</details>

### Misc

<details>
<summary>Buy Premier Balls</summary>

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/premier.png" width="400" />

`Buy Premier Balls` - Start the bot in any PokeMart UI with the cursor over regular Poke Balls. The bot will buy Poke Balls in quantities of 10 until the script is stopped, or there is no money left to buy batches of 10.

</details>

<details>
<summary>Reporting Mode</summary>

<img src="https://github.com/40Cakes/pokebot-bizhawk/blob/main/.github/wiki/images/reporting_mode.png" width="600" />

`Reporting` - Generates reports with data captures whenever the `trainer_info` object changes.

Reports are generated into the ./reporting folder.

Set `enable_input` to false in `pokebot.lua` before running this mode so you can control your character.

Warning: the report captures a lot of data and can get very large if left running for too long.

</details>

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

`bot_instance_id` - string

Use this when running multiple instances of the bot.

Edit the `pokebot.lua` file and set `bot_instance_id` (at the top of the file) to the same value in `config.yml`, use a unique string per bot instance.

You will need to a separate `pokebot-bizhawk` folder per bot instance, and stats will be separately tracked in their respective folders.

For example, you can have 5 instances named:
- `my_bot_1`
- `my_bot_2`
- `my_bot_3`
- `my_bot_4`
- `my_bot_5`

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