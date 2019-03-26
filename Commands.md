# Commands That PRA Adds Into the Game
### PRA
'/pra' Is the base command of the mod and has two arguments, with more subarguments.
- '/pra help' gives a list of all of the commands that the mod adds in.
  - You can then do '/pra help <command>' to get the usage of a given command.
- '/pra setConfig' only has one subargument at this time which is the only config available, legendRerollKeepIVs.
  - This allows you to modify the config from the console or while on the server by setting it to true or false.
  - '/pra setConfig' legendRerollKeepIVs [true | false]
  - If you do the command without entering true or false, it will tell you what the config is currently set to.

### RandomIV
'/randomiv' Allows you to give a player a pokemon that has random IVs within a certain range.
- Base usage of the command is '/randomiv <player> <pokemon> <lowiv> <highiv> [specs]'
  - How it works is by entering the lower IV value then the higher value as the range. So, if you were to do the command like '/randomiv <player> <pokemon> 0 10', it would give the specified player the specified pokemon with IVs between 0 and 10.
  - If lowiv and highiv are equal to eachother, all of the given pokemon's IVs would be equal to that number.
  - The command also fully supports any of the specs found at https://pixelmonmod.com/wiki/index.php?title=Pokemon_spec
    - The only thing is if you try and enter in your own IV spec in the specs, it will be overwritten by the command.

### Reroll



