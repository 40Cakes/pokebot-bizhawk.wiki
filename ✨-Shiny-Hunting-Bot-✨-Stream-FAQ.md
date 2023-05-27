This page contains answers to questions frequently asked in the live chat of the stream, please check that your question hasn't already been answered here before asking anything. Any questions about running the bot for yourself should be asked in the `#bot-support❓` channel of [the Discord server](https://discord.com/invite/CXQDjGSeyV).

# I have no idea what's happening!

A basic explanation of what this bot is doing is covered in [the explanation video](https://www.youtube.com/watch?v=6kA1_-FhnAQ), but if you stumbled on the livestream and have no idea what’s going on then here’s the short version.

This bot is attempting a **Professor Oak's Living Shiny Dex Challenge** in Pokémon Emerald. TL;DR this means obtaining one of every single Pokémon as soon as it's available, all of which must be shiny. A breakdown of all of the challenges being mixed together here is that:
- The **Professor Oak's Challenge** requires you to obtain one of every single Pokémon available to you before you can fight the next Gym leader(/the League) and continue with the game. This means catching one of each Pokémon available and evolving it as far as it can go - Pokémon that require items to evolve that we can’t get yet will be evolved as soon as the item becomes available.
- A **Living Dex** means having one of every single Pokémon in your boxes - if a Pokémon can evolve, you will need one of each. For example, you will need 3 Ralts: one to stay as a Ralts, one to evolve into a Kirlia, and a third and final one to evolve into a Gardevoir. _(Gallade doesn’t exist in Gen III, before anyone asks)_ 
- As this is a **Shiny Dex**, every single one of these Pokémon also has to be **shiny**. A **shiny Pokémon** is a rare version of a Pokémon with different colours than normal and a special sparkling animation when sent into battle. 
  - **In Emerald, there is a 1 in 8,192 chance for a Pokémon to be shiny.**

# Helpful chat commands

- `!faq` - Will link you to this page!
- `!target` - Responds with the current shiny target and its encounter rate.
- `!guide` - Links to the [Emerald Version Professor Oak's Challenge Guide by Mewlax](https://docs.google.com/document/d/1cn5awGNEVZx3wuv-2EsIn3e746RfH5-Spm7mnP-_PxU)
- `!map` - Links to a [Map of Pokemon Emerald](https://pkmnmap.com/) (click on a location to view spawn rates): 
- `!shiny_value` or `!sv` - [Bulbapedia page](https://bulbapedia.bulbagarden.net/wiki/Personality_value#Shininess)
- `!download` - Currently links to the Discord's `#download` channel, it will move to this GitHub repo in the future
- `!discord` - https://discord.gg/CXQDjGSeyV
- `!twitter` - https://twitter.com/40_Cakes

# What does X mean?

- ## Phase
  - A term used by shiny hunters to refer to the amount of Pokémon encountered since the last shiny Pokémon.
  - For example, if you were trying to find a shiny Lotad, and after 8,931 encounters you found a shiny Wurmple, you have now ‘**phased**’ and the counter is reset to zero.

- ## SV
  - Calculated from a Pokémon's Personality ID (PID), a Pokémon's **SV** (or **Shiny Value**) is a number between 0 and 65,535. If this number is **less than 8**, the Pokémon will be shiny!
  - In Generation VI and later, this is doubled and any number less than 16 will be shiny.
  - See the [Bulbapedia page](https://bulbapedia.bulbagarden.net/wiki/Personality_value#Shininess) for more.

- ## TID and SID
  - Your **TID** and **SID** (short for **Trainer ID** and **Secret ID**) are numbers assigned to you at the start of the game. These are two of the three numbers that the game uses in its calculations to decide if a wild Pokémon is shiny or not.
  - See the [Bulbapedia Page](https://bulbapedia.bulbagarden.net/wiki/Trainer_ID_number) for more.

- ## PID
  - Short for **Personality ID**, this is a number the game creates and assigns when generating a Pokémon. This determines different properties of the Pokémon, such as gender, nature and ability. Most importantly, this is one of the three numbers used to decide if a Pokémon is shiny or not.
  - See the [Bulbapedia Page](https://bulbapedia.bulbagarden.net/wiki/Personality_value) for more.

# Stream F.A.Qs
Answers to questions frequently asked in the live chat of the stream, please check that your question hasn't already been answered here before asking anything.

## What is the bot doing?
  - ### What is the bot currently looking for?
    - The chat command `!target` will respond with the Pokémon currently being searched for and its encounter rate.

  - ### What does the bot need to get?
    - A list of Pokémon the bot needs to catch before the next badge is in the description. The top right panel of the stream overlay also displays every Pokémon in this part of the challenge, how many it has caught and how many more it needs. The top of the bottom right panel has a progress bar for progress to the next badge, and how many badges the bot has accquired.
    - [A full guide](https://docs.google.com/document/d/1cn5awGNEVZx3wuv-2EsIn3e746RfH5-Spm7mnP-_PxU/edit) to the **Emerald Professor Oak’s Challenge** can also be found in the description. This lays out each section, which Pokémon will need to be caught and evolved in it, and any Pokémon that we can’t evolve yet, but will need to later.

  - ### How long has the bot been playing?
    - A timer can be found at the top of the bottom right panel on the overlay. 
    - The bot started on the **1st January 2023 AEST**. (**31st December 2022 UTC**.)

## What does the bot do?

  - ### What happens when the bot encounters a shiny?
     - The bot will first have Breloom put the Pokémon to sleep with Spore. Then, it will throw balls until it catches it. 
     - Once the Pokémon has been caught, the bot saves the game.

  - ### Does the bot catch extra shiny Pokémon it encounters?
     - Yes, the bot catches every shiny, not just the ones it needs.

  - ### What if the bot runs out of box space? / What will you do with the extra shinies?
    - Extra Pokémon in boxes will be transferred to another save file via save editing once the boxes start to get full. 
    - What happens to them after that is undecided.

   - ### What if the bot runs out of Pokéballs?
     - The bot has thousands of Pokéballs, that won't be a problem
     - See the question below for details.

   - ### How does the bot have so many items?
     - Items were farmed with the Pickup ability. 
     - The Pickup ability item table for Emerald [can be found here.](https://bulbapedia.bulbagarden.net/wiki/Pickup_(Ability)#Pok.C3.A9mon_Emerald)

   - ### How does the bot reset for shiny starters?
     - The bot waits for a new, untested frame when resetting for shiny starters.

   - ### How does the bot hunt for static encounters, like Rayquaza?
     - The bot uses the run away method that shiny hunters use. Examples of the bot doing this can be found in the `#running-examples` channel of [the Discord](https://discord.com/invite/CXQDjGSeyV).

   - ### When does the bot save?
     - The bot saves after it catches a shiny - saving more often isn't necessary since in the event of a crash nothing would be lost.

## "Will the bot...?"

- ### Will the bot use trades? / Will the bot do trade evolutions?
  - No. The bot will be using a single Emerald version only.

- ### Will the bot use RNG Manipulation?
  - No. 

-  ### Will the bot use the repel trick?
   - Yes, where possible.

-  ### Will the bot use breeding to hunt Pokémon with low encounter rates?
   - Yes.

-  ### Will the bot check if the eggs are shiny before they hatch?
   - No. The bot can check this but on stream the bot will hatch all eggs.

-  ### Will the bot use emulator speedup/throttling?
   - No. ​Some people in the Discord run the bot unthrottled, but we obey the laws of time and physics in this stream.

-  ### Will the bot battle trainers and gyms by itself?
   - No, these will be done manually.

-  ### Will the bot hunt event Pokémon like Latias/Latios/Mew/Etc?
   - Yes. The tickets and event flags will be edited into the save, and will be done at the end of the challenge.

## What's up with that?

-  ### Why is there a non-shiny Breloom named B?
   - When a shiny Pokémon enters battle, a short sparkle animation is played. Over a long period of time, these extra seconds add up and reduce the amount of Pokémon the bot can see per hour.
   - The same goes for names, the longer the name the longer each encounter becomes. For these reasons, a non-shiny Breloom with a single-character name is used.

-  ### Why is the bot running around the outside of the grass like that?
   - Because it looks cool.

-  ### What's with those Pokémon in the background? Can they be shiny?
   - They're just there for decoration, and yes they can be shiny - they even have a boosted rate!

## Pokémon F.A.Qs

-  ### What is the chance of a shiny Pokémon in Emerald?
   - 1 in 8,192

-  ### What is the chance of a Pokémon having 6 perfect IVs?
   - 1 in 1,073,741,824

-  ### What about a shiny with 6 perfect IVs?
   - 1 in 8,796,093,000,000

-  ### What about a shiny seedot with 6 perfect IVs?
   - Wild Seedot actually can't be generated with perfect IVs, but if they could it'd be 1 in 879,609,300,000,000.

## Seedot F.A.Qs
Because it's gotten to this point.

-  ### What are the odds for shiny Seedot?
   - Seedot is a **1% encounter**. This makes the odds of a shiny Seedot **1 in 819,200**.

-  ### Can't you go somewhere else where it's more common?
   - Even if we weren't forced to hunt on this route because of the rules of the challenge, no. Seedot is a 1% encounter in every single route in the game where it shows up. The same goes for Nuzleaf.

-  ### How long has Seedot taken?
   - Seedot has been hunted non-stop since **20th Feb 2023 UTC**. 
   - Seedot hunt encounters are roughly `[whatever the total encounters is] - 243,406`.

-  ### Why are you hunting just the Seedot and not all the other Pokémon on other routes?
   - After Seedot took a long while, the bot was moved over to other routes to do just that. People complained because they wanted Seedot, so now you're stuck hunting for Seedot until we get one. After we get one Seedot, we'll get the rest of the Pokémon we need before the badge and then get the last Seedot.
   - Remember: you did this.

-  ### Will everything take this long?
   - Probably not, Seedot is expected to be the single worst part of the whole challenge. 
   - Seedot has a 1% encounter rate, and is the only Pokémon with an encounter rate this low we will need to get before we have access to breeding and can guarantee all 'encounters' will be Seedot. As we don't have bikes, running is the fastest we can move, and the repel trick will not work on Seedot.

-  ### What about other 1% encounters like Volbeat or Keckleon?
   - We will have access to breeding and bikes by then.

-  ### What about Feebas?
   - Feebas is a 50% encounter once you find the tile. 

-  ### How long is Seedot going to take?
   - ![](https://cdn.betterttv.net/emote/5d61b1b14932b21d9c332f1b/3x.webp)