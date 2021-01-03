# Commands That PRA Adds Into the Game
### PRA
'/pra' Is the base command of the mod and has two arguments, with more subarguments.
- Permission: pradditions.command.pra
- '/pra help' gives a list of all of the commands that the mod adds in.
  - You can then do '/pra help < command>' to get the usage of a given command.
- '/pra setConfig' only has one subargument at this time which is the only config available, legendRerollKeepIVs.
  - This allows you to modify the config from the console or while on the server by setting it to true or false.
  - '/pra setConfig' legendRerollKeepIVs [true | false]
  - If you do the command without entering true or false, it will tell you what the config is currently set to.

### RandomIV
'/randomiv' Allows you to give a player a pokemon that has random IVs within a certain range.
- Permission: pradditions.command.randomiv
- Base usage of the command is '/randomiv < player> < pokemon> < lowiv> < highiv> [specs]'
  - How it works is by entering the lower IV value then the higher value as the range. So, if you were to do the command like '/randomiv < player> < pokemon> 0 10', it would give the specified player the specified pokemon with IVs between 0 and 10.
  - If lowiv and highiv are equal to eachother, all of the given pokemon's IVs would be equal to that number.
  - The command also fully supports any of the specs found at https://pixelmonmod.com/wiki/index.php?title=Pokemon_spec
    - The only thing is if you try and enter in your own IV spec in the specs, it will be overwritten by the command.
- '/randomiv' can also be executed with its alias '/riv'

### RerollIV
'/rerolliv' Allows you to reroll the IVs of any pokemon in a player's party
- Permission: pradditions.command.rerolliv
- The command has two base usages:
  - '/rerolliv < player> < slot>' 
  - '/rerolliv < player> < slot> < lowiv> < highiv>'
-  The first usage just requires a player, and a slot number. 
  - The slot number can be a number 1-6, or you can enter the world "random" for it to choose a random slot in the specified player's party.
  - The end result is the pokemon in the selected slot has their IVs randomized
  - If the pokemon in the slot is a legendary, and the config legendRerollKeepIVs is set to true, then that legendary will still have at least 3 IVs that are 31 just like they would if they were caught in the wild.
- The second usage works similar to the RandomIV command, where it requires a lowiv and a highiv to be entered.
  - The selected pokemon's IVs will be randomized within the bounds of the two values that you give.
  - Once again, if the pokemon is legendary and the config option is set to true, then the pokemon will maintain 3 IVs that are 31, along with 3 stats that are within the bounds that you give.
- '/rerolliv' can also be executed with its aliases '/rr' and '/rerollivs'.

### ClearParty
'/clearparty' allows you to be able to quickly wipe the pokemon in your own, or someone else's, party. This can be useful when you are testing something that requires you to need an open party, or someone has cheated in pokemon in the party somehow.
- Permission: pradditions.command.clearparty
- This command has a few different usages:
  - '/clearparty [player]'
  - '/clearparty < slot to keep>' 
  - '/clearparty < player> < slot to keep>'
- Using '/clearparty' without a specified player will just target yourself, otherwise it targets the specified player.
  - This executing this command will require you to enter the command twice, as it will warn you that those pokemon will not be retrievable afterwards.
- '/clearparty < slot to keep>' will target yourself, and will allow you to delete all of the pokemon in your party except for the pokemon in the selected slot (if there is one) so that you are not left with 0 pokemon in your party.
- '/clearparty < player> <slot to keep>' does the same as the command above except it executes it on the specified player
- '/clearparty' can also be executed with its alias '/cp'

### PokeCry
'/pokecry' allows you to play the cry of a pokemon.
- Permission: pradditions.command.pokecry
- The command has one base usage:
  - '/pokecry < player> < pokemon> [volume] [pitch] [gender]'
    - The volume can be a number 0 or above.
    - The pitch can be any number between 0 and 2.0
    - The gender is only required for certain pokemon that have a different cry depending on their gender.
      - For example: Trapinch has a different cry whether it is male or female, so you would enter an f or m
- If there is no sound outputted by the command, either the pokemon does not have a cry implemented in pixelmon yet, or it has gender specific cries.
- '/pokecry' can also be executed with its alias '/cry'

### PokeSound
'/pokesound' allows you to play various sounds added by the Pixelmon mod.
- Permssion: pradditions.command.pokesound
- The command has one base usage:
  - '/pokesound < player> < sound> [volume] [pitch]'
    - The volume can be a number 0 or above.
    - The pitch can be any number between 0 and 2.0
- '/pokesound' can also be executed with its alias '/ps'

### Release
'/release' allows you to release pokemon from your party or your box with ease.
- Permission: pradditions.command.release base and pradditions.command.release.other to use on other players
- This command has a couple of uses:
  - '/release [player] < partyslot>
    - Only need to input a player name when targeting someone other than yourself.
    - So to release slot 1 of your party is just '/release 1'
  - '/release [player] < box> < slot in box>
    - Once again only need a player name when targeting someone else.
    - Each box has 30 slots, so release the last pokemon in box 1 would be '/release 1 30'
- If you target a Legendary, or a shiny pokemon, with this command, you will be asked to confirm your choice by running the command over again. 




