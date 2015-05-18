A list of all commands:

'''Note: the <code>game</code> parameter is not needed once you have interacted with a game. It will automatically default to the last game that you interacted with.'''



## Bm

### Game

#### Create

Description: Creates a game with the name given by <code>game</code>. All future commands must use this name to reference the game. if <code>arena</code> is specified, then the game will be initially built using that arena.

Usage: <code>bm game create &lt;game&gt; [arena]</code>

Permission: bomberman.dictator

#### Convert
Description: Converts the structure you are looking at into a bomberman arena. <code>game</code> will be the name of the game and the arena style.

Usage: <code>bm game convert &lt;game&gt;</code>

Permission: bomberman.dictator

#### Destroy
Description: Destroys a game. Completely removes the game from the world making all blocks revert to how they were before the game was created.

Usage: <code>bm game destroy &lt;game&gt;</code>

Permission: bomberman.dictator

#### Forget
Description: like <code>bm game destroy</code> but does not destroy the arena.

Usage: <code>bm game forget &lt;game&gt;</code>

Permission: bomberman.dictator  


#### Join
Description: Makes the player join into a game

Usage: <code>bm game join &lt;game&gt;</code>

Permission: bomberman.player

#### Leave
Description: The player will leave the game they are joined into

Usage: <code>bm game leave</code>

permission: bomberman.player

#### Protect
Description: Protects the game's arena from griefing. Only players with "bomberman.void-protection" permision will be able to by-pass the protections. This will '''not''' effect the players that are playing bomberman.

Usage: 
* <code>bm game protect &lt;game&gt; &lt;true/false&gt;</code> - enable/disable protection
* <code>bm game protect &lt;game&gt; &lt;option&gt; &lt;true/false&gt;</code> - enable/disable a specific protection option. this may be :
** <code>placing</code> - protects from blocks being placed
** <code>pvp</code> - protects from players hitting other players
** <code>destroy</code> - protects blocks from being destroyed
** <code>damage</code> - protects players from being damaged from any source
** <code>fire</code> - protects the arena from fire damage
** <code>explosion</code> - protects from any type of explosion

Permission: bomberman.dictator

#### List
Description: Lists all games

Usage: <code>bm game list</code>

Permission: bomberman.observer

#### Info
Description: Displays information about the game

Usage: <code>bm game info &lt;game&gt;</code>

Permission: bomberman.observer

#### Set
Description: Sets specific atributes about the game.

Usage: <code>bm game set &lt;atribute&gt; &lt;value&gt;</code>

Valid attributes are:
* <code>arena</code>
* <code>autostart</code>
* <code>autostartdelay</code>
* <code>bombs</code>
* <code>fare</code>
* <code>handicap</code>
* <code>lives</code>
* <code>minplayers</code>
* <code>power</code>
* <code>prize</code>
* <code>suddendeath</code>
* <code>timeout</code>

Permission: bomberman.dictator

#### Force
Description: Contains commands that the game would normally do by itself

##### Start
Description: Forces the game to start. This will normally happen once the minimum amount of players have joined.

Usage: <code>bm game force start &lt;game&gt;</code>

Permission: bomberman.operator


##### Stop
Description: Forces the game to stop. This will normally happen once all but one player has died

Usage: <code>bm game force stop &lt;game&gt;</code>

Permission: bomberman.operator

##### Reset
Description: Forces the game to reset; ie, rebuild the arena to a pristine state. This will normally happen directly after a game has finished.

Usage: <code>bm game force reset &lt;game&gt;</code>

Permission: bomberman.operator

### Arena

#### Create
Description: Creates an arena with the name given by <code>arena</code>. All future commands must reference the arena by this name. The arena will be made from the structure you are looking at.

Usage: <code>bm arena create &lt;arena&gt;</code>

Permission: bomberman.arena

#### Edit
Description: Any blocks placed/destroyed by the player will be editing in the game's arena. This will effect all games that reference that arena.

Usage: 
* <code>bm arena edit &lt;game&gt;</code> - starts edit mode (must be called '''before''' placing the blocks)
* <code>bm arena edit save</code> - saves changes made
* <code>bm arena edit discard</code> - removes all changes
* <code>bm arena edit ignore</code> - exit edit mode without saving changes

Permission: bomberman.arena

#### Delete
Description: permanently deletes an arena's save file

Usage: <code>bm arena delete &lt;arena&gt;</code>

Permission: bomberman.arena

#### List
Description: Lists all the possible arenas

Usage: <code>bm arena list</code>

Permission: bomberman.observer

### Sign

#### Add
Description: adds a command to a block. Note: the block does not have to be a sign and a single block can have multiple signs. Also, commands on blocks will get stored in an arena's save file.

Usage: <code>bm sign add &lt;command&gt;</code> (then click on a block)

Permission: bomberman.sign-maker

#### Remove
Description: Removes all commands from a block.

Usage: <code>bm sign remove</code>

Permission: bomberman.sign-maker
### Language

#### Set
Description: sets the language of the player (see [Localisation](https://github.com/mdsimmo/Bomberman/wiki/Localisation) for more info)

Usage: <code>bm language set &lt;language&gt;</code>

Permission: bomberman.observer

#### FromLua

Description: imports a language from a lua file (see [Localisation](https://github.com/mdsimmo/Bomberman/wiki/Localisation) for more info)

Usage: <code>bm language fromlua &lt;textfile&gt; &lt;languagename&gt;</code>

Permission: console only

#### ToLua

Description: exports a language to a lua file (see [Localisation](https://github.com/mdsimmo/Bomberman/wiki/Localisation) for more info)

Usage: <code>bm language tolua &lt;textfile&gt; &lt;languagename&gt;</code>

Permission: console only

### Other Commands

#### Reset Health
Description: Due to a bug, bomberman will sometimes permanently set a player's max health to 3 hearts. As a quick fix, this command can be used to reset the players max health.

Usage: <code>bm resetheath &lt;player&gt; [amount]</code>

Permission: console only