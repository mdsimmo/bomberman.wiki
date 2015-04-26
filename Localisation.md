Almost all messages and command names in Bomberman are fully customisable to suit whatever language/preferences your sever uses. This page details how to create your own translation.

**Note: Localisation is only possible in v0.1.0 and up**

## File structure
To create a translation, create a new text file in the /plugins/bomberman/ directory. For Bomberman to find the file, the file needs to end in ".lang". The language's name will be whatever precedes ".lang". For instance, "french.lang" will be called "french". 

Language files use a [YAML syntax](http://en.wikipedia.org/wiki/YAML). Here is a segment of a French translation:

    player:
        busy: Vous êtes déjà faire quelque chose dans le jeu {game}
    editmode:
        builddenied: Vous ne pouvez pas construire à l'extérieur en mode édition
    destroydenied: Vous ne pouvez pas détruire les blocs extérieurs en mode d'édition
    game-play:
        teleport-denied: '{RED|Vous ne pouvez pas téléporter tout partie d''un jeu}'

If you don't want to translate the entire language file, you can specify the language that should be used when ever an entry is missing. To do this, add "language-default" to the file. You can even chain several languages together if you want to; but beware of circular loops: never state the backup language to be itself! 

"English" is the language that is built into bomberman code. If you wish to override some of the messages, you can create an "english.lang" file and override the built-in messages. Note: If you do this, do NOT put "english" as the backup language as it would cause a circular loop. Just delete the line.

You can specify the language that player's will see by default by adding "language-default" in the config file.

## Message syntax
Bomberman uses it's own little syntax for ease of writing messages.

### Colors
Messages can be colored like so:

    {Green|my message is {Blue|multi} color }

Note that this is much better than the [formatting codes](http://minecraft.gamepedia.com/Formatting_codes) in Minecraft as it starts and ends colors in the right places. Also, messages embedded into other messages will be formatted correctly. The color values must match (case insensitively) to the values specified in [Bukkit code](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/ChatColor.html).

### Equations
Equations are easy to implement. The syntax is as follows:

    {=|equation}

The equation parser uses [exp4j](http://projects.congrace.de/exp4j/index.html), so anything that it understands the equation parser will understand - which is most basic operations/functions. Bomberman has also added the "sign( n )" function (which returns -1, 0 or 1 for negative, 0 or positive numbers respectively)

### Switch clause
The switch statement can be used similar to a large if statement. It's syntax is:

    {switch|value|test1|result1|...|testn|resultn|default}

This is much the same as the pseudo code:
    if value == test1:
      return result1
    ...
    else if testn == value
      return resultn

The comparison is a string comparison, so, "10.0" is **not** equal to "10" or "1e1" (but I will change it to do so in a future update). Also, **switch statements must have a default argument**.

Sometimes, multiple values should have the same result. This can be done by adding a comma between the test values. eg:

   {switch|1|0|zero|1,2|I will get chosen|default}


### Arguments
Many of the messages will have arguments passed to them. A message can use that argument like so:

    The value of 'value' is: {value}

"{value}" will then be replaced with whatever "value" was. 

Some arguments (see below) take sub arguments which can be specified with the '|' symbol:

    The game has {game|players} players

You can also chain arguments together if the returned value takes further arguments

   The game is {game|arena|ysize} blocks tall

Furthermore: arguments can be used in equations and colors:

   The volume of {arena} is {Green|{=|{arena|xsize}\*{arena|ysize}\*{arena|zsize}} blocks}

Note: only arguments that return a number are allowed in equations.

#### Sub argument lookup chart

 Argument    |   Sub-args
-------------|------------------------
   game      | _none_: same as _name_
             | name: the game's name
             | arena: the game's arena
             | players: the amount of players currently joined
             | minplayers: the minimum amount of players
             | maxplayers: the maximum amount of players
             | power: the amount of power a player starts with
             | bombs: the amount of tnt a player starts with
             | lives: the amount of lives a player starts with
             | fare: the game's entry fare
             | prize: the game's prize
             | haspot: 'true' if the prize is a pot. 'false' otherwise
             | timeout: how long the game runs before timeout
             | suddendeath: how long the game runs before suddendeath
             | x,y,z: the x.y.z location of the game
             | state: the state the game is in. One of: "playing", "waiting", "starting", "ending".
  arena      | _none_: same as name
             | name: the area's name
             | (x,y,z)size: the size in the x,y and z directions
  command    | _none_: same as name
             | name: the name of the command
             | path: the full path of the command (without leading slash)
             | usage: the commands usage
             | description: the commands description
 player      | _none_: same as _name_
             | name: the player's name
             | lives: the player's current lives left (if in a game)
             | bombs: the player's current bombs (if in a game)
             | power: the player's current power (if in a game)
             | handicap: the player's handicap level (if in a game)
 item        | _none_: a basic description of the item
             | material: The items material type
             | amount: item stacks quantity
 block       | _none_: same as material
             | material: the block's material
             | x,y,z: the block's x,y and z co-ordinates

## Default/english lang file

Note: The comments are a work in progress. I'll get around to finishing them soon...

```YAML
format:
  # How a basic message looks
  # {message}: the message being sent
  message: '{green|[Bomberman]} {message}'
  # How to format a heading
  # {type}: the titles category (e.g. list, Help ...)
  # {title}: The title
  heading: '{yellow|--------} {type}: {title} {yellow|---------------}'
  # How to format a list of key-value pairs
  # {title}: the maps key
  # {value} the map's value 
  map: '{gold|{title}:} {value}'
  # How to display a list
  # {value}: the value of the list
  list: ' {gold|*} {value}'
# A list of words for general use. Do not assume any arguments
word:
  game: Game
  arena: Arena
  help: Help
  list: List
  info: Info
  description: Description
  usage: Usage
  extra: Extra
  commands: Commands
  example: Example
  'true': 'true'
  'false': 'false'
# Commands stated when a player joins a game
join:
  # The player did not say which game to join
  specify-game: You must specify a game to join
  # The game has no spare spawn points
  # {game}: the game attempted to be joined
  game-full: Game {game} is full
  # Players does not have the required fare
  # {game} the game joining
  poor-man: You need {game|fare} to join {game}
  # A player has joined the game. Sent to all observers of a game
  # {game}: the game joined
  # {player}: the player who joined 
  player-joined: '{player} joined game {game}'
player:
  # Called when trying to join/edit while editing/playing
  # {game}: the game currently busy in
  busy: You're already doing something in game {game}
editmode:
  # Sent when a player builds outside of an arena
  # {game}: the game editing
  builddenied: Cannot build outside while in editmode
  # Sent when a player destroys blocks outside of an arena
  # {game}: the game editing
  destroydenied: Cannot destroy blocks outside while in editmode
# Messages sent concerning actions during a game. All commands have a {game} argument.
# Messages with 'players', 'observers' and 'all' sub paths will be sent to the different groups of players.  
game-play:
  # Sent when a player tries to teleport while playing
  teleport-denied: '{RED|Cannot teleport while part of a game}'
  # Sent to player who hit someone else
  # {attacker}: the player who placed the bomb (same as {sender})
  # {defender}: the player who got hit
  hit-opponent: You hit {defender}
  # Sent when a player gets hits themselves
  # {attacker}: the player (same as {sender})
  # {defender}: the player (same as {sender})
  hit-suicide: You hit yourself
  # Sent to player who got damaged
  # {attacker}: the player who hit this player
  # {defender}: this player (same as {sender})
  hit-by: You were hit by {attacker}
  # Sent to player who killed another player
  # {attacker}: this player (same as {sender})
  # {defender}: the player who died
  kill-opponent: '{YELLOW|You killed {defender}}'
  # Sent to a player who killed them-self
  # {attacker}: this player
  # {defender}: this player
  kill-suicide: '{RED|You killed yourself!}'
  # Sent to a player who has been killed
  # {attacker}: the player who killed this player
  # {defender}: this player
  killed-by: '{RED|Killed by {attacker}}'
  # Informs all the other players not involved that a player died
  # {player}: the player who died 
  player-killed:
    players: '{player} is out!'
    observers: '{yellow|{player} died in game {game}!}'
    all: ''
  # Informs all players of a game that a player left
  # {player}: the player who left
  player-left:
    players: '{player} left'
    observers: '{player} left game {game}!'
    all: ''
  # Called when a player drinks a potion during sudden death
  no-regen: No regen in sudden death!
  # Sent when a game's auto-start countdown timer beings counting
  # {time}: time till the game starts
  starting:
    players: Game {game} is starting soon
    observers: Game {game} is starting soon. Type {aqua|/bm game join {game}} to play!
    all: Game {game} is starting soon. Type {aqua|/bm game join {game}} to play!
  # Sent as the game timer counts down. Called ever 
  # {time}: the time till the game begins
  count:
    players: Game starting in {time} seconds...
    observers: Game {game} starting in {time} seconds...
    all: ''
  # Sent when the game starts
  started:
    players: '{YELLOW|Game started!}'
    observers: Game {game} started!
    all: Game {game} started!
  # sent when the count-down stops because a player left
  stopped-count:
    players: Not enough players remaining. The countdown timer has been stopped
    observers: ''
    all: ''
  # Called when a game finishes
  game-over:
    players: '{YELLOW|The game is over!}'
    observers: Game {game} is over!
    all: ''
# Messages related to events concerning sudden death
# All these commands have a {game} argument that has been omitted
suddendeath:
  # Count down fro when sudden death is about to occur
  # {time}: time till sudden death in seconds 
  count:
    players: Sudden death in {time} seconds...
    observers: ''
    all: ''
  # Sudden death has just started
  start:
    players: '{RED|Sudden death started!}'
    observers: Sudden death started in {game}
    all: ''
# Messages related to timeout
# All these commands have a {game} argument
timeout:
  # Countdown for when game is about to end
  # {time}: time till the game ends
  count:
    players: Time out in {time} seconds...
    observers: ''
    all: ''
  # Timeout has just started
  start:
    players: Game timed out!
    observers: Game {game} timed out!
    all: ''
# See 'scores.announce'. This is only used in v0.1.0
score:
  anounce: 'The winners are:'
# Display of scores when a game ends
scores:
  # A message that precedes 'scores.winners'
  # {game}: the game
  announce: The winners of {game} are:
  # How to show the list of winners. This will be shown to all game's observers
  # The first 8 winners will have this line displayed for them
  # {game}: the game
  # {player}: the winner
  # {place}: the players position (as a number)
  winners: ' {gold|{switch|{place}|1|1st|2|2nd|3|3rd|{place}th}:} {player}'
# All messages that can be displayed when executing a command. All these messages will only be
# shown to the player who ran the command. 
# All the messages have a {command} argument
command:
  # Shown when a player tries to run a command they do not have permission to use
  deny-permission: '{RED|You do not have permission to use /{command}!}'
  # Shown when the player uses a command incorrectly
  # {attempt}: the string that the player typed
  incorrect-usage: '{RED|Incorrect usage: {command|usage}}'
  # Shown when a player types a command that does not exist
  # {attempt}: the string that the player typed
  unknown-command: '{RED|Unknown command: {attempt}}'
  # Shown to the console when it tries to run a command that needs to be done as a player 
  must-be-player: You must be a player
  # Shown when a command needs a number but they typed something else
  # {number}: the string of what they typed (this will _not_ be a number)
  invalid-number: '{number} is not a valid number'
  # Shown when a command asks for a player but the player does not exist
  # {player}: the player that was typed (is not a valid player)
  invalid-player: Cannot find {player}
  # Shown when a command asks for a material type but receives something else
  # {material}: the string of the material that the player typed
  invalid-matierial: Unknown material {material}
  # Shown when an invalid arena name is passed to a command
  # {arena}: the arena that was typed ( not a valid arena )
  invalid-arena: Arena {arena} does not exist
  # Shown when an invalid game is passed to a command
  # {game}: the game that was typed (not a valid game)
  invalid-game: Game {game} not found
  # The base command details
  bomberman:
    description: Main command for Bomberman
  # details for '/bm arena'
  arena:
    name: arena
    description: Arena management commands
  # details for '/bm arena list'
  arenalist:
    name: list
    description: List available arena types
    usage: /{command|path}
    example: ''
    extra: ''
    # Shown when there are no arena's
    no-arena: No arenas
  # details for '/bm arena create'
  arenacreate:
    name: create
    description: Create a new arena type for games to use
    usage: /{command|path} <arena>
    example: /{command|path} redPuddingArena
    extra: Look at the arena when using. Natural blocks are ignored when detecting structures
    # Shown when the arena detection algorithm starts
    # {arena}: the name of the arena that will be created (not a valid arena) 
    started: Arena {arena} is being created... (it may take a while)
    # Shown when the player was not looking at any block
    # {arena}: the name of the arena attempted to be constructed (not a valid arena)
    notarget: You must look at a block
    # Shown when the arena exceeds the max build size
    # {maxstructuresize}: the maximum amount of blocks that can be in an arena
    # {arena}: the name of the arena attempted to be constructed (not a valid arena)
    too-big: Max build size exceeded! {maxstructuresize} blocks maximum. Creation cancelled
    # Shown when the arena is only one block
    # {arena}: the arena created
    very-small: Structure is only a single block! Were you looking at a natural block?
    # Shown when the arena being created tries to override an arena that is in use by a game
    # {game}: a game that is using the arena's name
    # {arena}: the arena that the game used
    in-use: Cannot change an arena that is being used by a game
    # The arena has finished being created
    # {arena} the created arena
    success: Arena {arena} created
  # Messages relating to '/bm arena delete'
  arenadelete:
    name: delete
    description: Deletes an arena permanently
    usage: /{command|path} <arena>
    example: ''
    extra: Only works if arena is not used by a game
    # The arena has been deleted
    # {arena}: the deleted arena (it _is_ a valid arena )
    success: Arena {arena} successfully deleted
    # The arena cannot be deleted because it is being used
    # {arena}: the arena attempted to be deleted
    # {game}: the game using the arena
    arena-used: Cannot delete arena {arena} since it is being used by game {game}
    # There was some error deleting the arena's file. Who knows what happened.
    # {arena}: the games arena
    # {file}: the game's file name
    error: Error deleting file {file}
  # Commands related to editing a game's arena
  arenaedit:
    name: edit
    description: Edit a game's arena
    usage: /{command|path} <game> <save|discard|ignore> (leave blank to start edit mode)
    example: ''
    extra: Editing a game's arena effects {RED|all} games using the same arena
    # word to save changes on an arena
    save: save
    # the word to discard changes ( revert all edits made ) 
    discard: discard
    # the word to quit edit mode but not to save changes
    ignore: ignore
    # Called to say that edit mode has been started
    # {game}: the game getting edited
    # {arena}: the arena being edited
    started: Editing arena {arena} through game {game}
    # Called to say that edit mode has already be started
    # {game}: the game trying to re-start edit mode in
    # {arena}: the arena getting edited
    already-started: You're already editing {game}
    # Message to say that edits have been saved
    # {game}: the game that has been edited
    # {arena}: the arena that has been edited
    changes-saved: Changes saved
    # Player tried to save/discard changes without being in edit mode
    # {game}: the game being edited
    # {arena}: the arena being edited
    prompt-start: Edit mode needs to be started first
    # Notice to say that all changes have been removed
    # {game}: the game that was being edited
    # {arena}: the arena that was being edited
    changes-removed: Changes removed
    # Notice to say that player has left edit mode with no changes save/discarded
    # {game}: the game that was being edited
    # {arena}: the arena that was being edited 
    changes-ignored: Edit mode quit
  # Messages relating to '/bm game force' 
  force:
    name: force
    description: Force actions on a game
  # Commands relating to '/bm game force reset'
  reset:
    name: reset
    description: Forcibly reset a game to its starting point
    usage: /{command|path} <game>
    example: ''
    extra: ''
    # The game's arena rebuild has started
    # {game}: the game being reset
    started: Game {game} resetting
    # The game's arena has finished being rebuilt 
    # {game}: the game 
    finished: Game {game} reset
  # Commands relating to '/bm game force start'
  start:
    name: start
    description: Forcibly start a game
    usage: /{command|path} <game>
    example: ''
    extra: ''
    # Message when a player starts an already started arena
    # {game}: the game attempted to be started
    already-started: Game {game} already started
    # The game has been started
    # {game}: the game that has been started
    success: Game {game} starting...
    # The game cannot be started because there is not enough players
    # {game}: the game
    more-players: There needs to be {game|minplayers} players
  # Messages relating to '/bm game force stop'
  stop:
    name: stop
    description: Forcibly stop a game
    usage: /{command|path} <game>
    example: ''
    extra: ''
    # The game hasn't been started so the game cannot be stopped
    # {game}: the game
    not-started: Game {game} hasn't started
    # The game has stopped
    # {game}: the game
    success: Game {game} stopped
  # Commands relating to '/bm game set arena'
  setarena:
    name: arena
    description: Change a game's arena
    usage: /{command|path} <game> <arena>
    example: ''
    extra: ''
    # The arena cannot be changed because the game is being played
    # {game}: the game
    game-in-progress: Game {game} in progress. Cannot change arena
    # The arena switch has been started
    # {game}: the game
    # {arena1}: the old (current) arena
    # {arena2}: the new arena 
    started: '{game}''s arena is switching from {arena1} to {arena2} '
    # The game's arena has finished being switched
    # {game}: the game
    # {arena1}: the old arena
    # {arena2}: the new (current) arena
    success: '{game}''s arena changed'
  # Commands relating to '/bm game set autostart'
  autostart:
    name: autostart
    description: Set if the game should autostart
    usage: /{game} <game> <true|false>
    example: ''
    extra: ''
    # autostart has been enabled
    # {game}: the game
    enabled: Autostart enabled in game {game}
    # Autostart has been disabled
    # {game}: the game
    disabled: Autostart disabled in game {game}
  start-delay:
    name: autostartdelay
    description: Change the delay on a game's automated start
    usage: /{command|path} <game> <seconds>
    example: ''
    extra: ''
    set: Autostart delay set to {game|autostart} seconds
  bombs:
    name: bombs
    description: Sets players' initial bombs
    usage: /{command|path} <game> <number>
    example: ''
    extra: ''
    set: Bombs set to {game|bombs}
  fare:
    name: fare
    description: Change a game's fare
    usage: /{command|path} <game> <material|none> [amount]
    example: ''
    extra: matirial must be the name in bukkit's code
    set: '{switch|{game|fare|amount}|0|Fare removed|Fare set to {game|fare}}'
    none: none
  handicap:
    name: handicap
    description: Gives a hanicap/advantage to a player
    usage: /{command|path} <game> <player> <level>
    example: ''
    extra: Negitive levels give an advantage
    set: '{switch|{=|sign({player|handicap})}|0|Handicap removed from {player}|-1|{player}''s
      avantage set to level {=|abs({player|handicap})}|{player}''s handicap set to
      level {player|handicap}}'
  lives:
    name: lives
    description: Sets players' initial lives
    usage: /{command|path} <game> <number>
    example: ''
    extra: ''
    set: Lives set to {game|lives}
  minplayers:
    name: minplayers
    description: Sets the min players before game can start
    usage: /{command|path} <game> <number>
    example: ''
    extra: ''
    set: Min players set to {game|minplayers}
    more-than-zero: Min players cannot be less than one
  power:
    name: power
    description: Sets players' initial power
    usage: /{command|path} <game> <number>
    example: ''
    extra: ''
    set: Power set to {game|power}
  prize:
    name: prize
    description: Change a game's prize
    usage: /{command|path} <game> <material|pot|none> [amount]
    example: ''
    extra: ''
    pot: pot
    none: none
    set: '{switch|{game|haspot}|true|Prize set to a pot|{switch|{game|prize|amount}|0|Prize
      removed|prize set to {game|prize}}}'
  set:
    name: set
    description: Change a game's settings
  suddendeath:
    name: suddendeath
    description: Sets when sudden death should happen
    usage: /{command|path} <game> <seconds>
    example: ''
    extra: ''
    'off': 'off'
    removed: Sudden death removed from {game}
    set: Sudden death set to {game|suddendeath} seconds
  timeout:
    name: timeout
    description: Sets a maximum game time
    usage: /{command|path} <game> <seconds>
    example: ''
    extra: ''
    'off': 'off'
    removed: Time out removed for game {game}
    set: Time out set to {game|timeout} seconds
  convert:
    name: convert
    description: Converts the structure under the cursor into a Bomberman game
    usage: /{command|path} <game>
    example: ''
    extra: Natural blocks are ignored when detecting structures
    game-exists: Game {game} already exists
    success: Game {game} created
  create:
    name: create
    description: Builds a Bomberman game
    usage: /{command|path} <game> [arena]
    example: ''
    extra: ''
    game-exists: Game {game} already exists
    started: Creation started...
    success: Game {game} created
    default-missing: The default arena {arena} is missing!
  destroy:
    name: destroy
    description: Destroy a game and revert the land to its previous state
    usage: /{command|path} <game>
    example: ''
    extra: 'See also: {aqua|/bm game forget <game>}'
    success: Game {game} destroyed
  forget:
    name: forget
    description: Forgets about a game but does not destroy/reset the arena
    usage: /{command|path} <game>
    example: ''
    extra: 'See also: {aqua|/bm game destroy <game>}'
    success: Game {game} forgotten
  game:
    name: game
    description: All commands related to game configuation
  gamelist:
    name: list
    description: Shows all existing games
    usage: /{command|path}
    example: ''
    extra: ''
    no-games: No games
    key: '{game}'
    value: '{game|status}'
  ignore:
    name: ignore
    description: Ignore all further messages from a game
    usage: /{command|path} <game>
    example: ''
    extra: ''
    success: Game {game} ignored
    not-watched: You where not observing {game}
  info:
    name: info
    description: Show information about a game
    usage: /{command|path} <game>
    example: ''
    extra: ''
    status: Status
    result: '{switch|{game|state}|waiting|Waiting|playing|In progress|starting|Starting|ending|Ending|unknown}'
    players: Players
    players-result: '{game|players}'
    min-players: Min players
    min-players-result: '{game|minplayers}'
    max-players: Max players
    max-players-result: '{game|maxplayers}'
    initial-bombs: Init bombs
    initial-bombs-result: '{game|bombs}'
    initial-lives: Init lives
    initial-lives-result: '{game|lives}'
    initial-power: Init power
    initial-power-result: '{game|power}'
    fare-result: '{switch|{game|fare|amount}|0|No fee|{game|fare}}'
    prize: Prize
    prize-result: '{switch|{game|haspot}|true|Pot at {game|prize}|{switch|{game|prize|amount}|0|No
      prize|{game|prize}}}'
    suddendeath: Sudden death
    suddendeath-result: '{switch|{game|suddendeath}|0,-1|Off|{game|suddendeath} seconds}'
    timeout: Timeout
    timeout-result: '{switch|{game|timeout}|0,-1|Off|{game|timeout} seconds}'
    arena: Arena
    arena-result: '{game|arena}'
  join:
    name: join
    description: Join a game
    usage: /{command|path} <game>
    example: ''
    extra: ''
    game-started: Game has already started
  leave:
    name: leave
    description: Leave the game
    usage: /{command|path}
    example: ''
    extra: ''
    not-joined: You're not part of a game
  protect:
    name: protect
    description: Protects the arena from griefing
    usage: /{command|path} <game> [protection-type] <on|off>
    example: ''
    extra: ''
    not-joined: You're not part of a game
    failed: Couldn't remove you
    enabled: enabled
    placing: placing
    pvp: pvp
    destroying: destroy
    damage: damage
    fire: fire
    explosion: explosion
    'on': Game {game} enabled {protection} protection
    'off': Game {game} removed {protection} protection
  scores:
    name: scores
    description: Displays the games scores
    usage: /{command|path} <game>
    example: ''
    extra: ''
  language:
    name: language
    description: Sets what language to use
    usage: /{command|path} <lang>
    example: ''
    extra: ''
    invalid: Unknown language {lang}
    success: Language set to {lang}
  signs:
    cant_break: Command blocks cannot be broken. Use {aqua|/bm sign remove}
    sign:
      name: sign
      description: Configures sign behaviour
    add:
      name: add
      description: Adds a command to a sign
      usage: /{command|path} <command>
      example: ''
      extra: ''
      prompt-click: Right click on the block to add the command to
      added: Command added
    remove:
      name: remove
      description: Removes all commands from a sign
      usage: /{command|path}
      example: ''
      extra: ''
      prompt-click: Right click on the block to remove commands from
      success: Commands removed
      no-commands: No commands found on this block
```