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

The equation parser uses [exp4j](http://projects.congrace.de/exp4j/index.html), so anything that it understands the equation parser will understand - which is most basic operations/functions.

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

   The volume of {arena} is {Green|{=|{arena|xsize}*{arena|ysize}*{arena|zsize}} blocks}

Note: only arguments that return a number are allowed in equations.

#### Sub argument lookup chart

**Note: Some of these are not yet implemented. Do not trust it!**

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
             | fare: the game's entry fare
             | prize: the game's prize
             | timeout: how long the game runs before timeout
             | suddendeath: how long the game runs before suddendeath
             | x,y,z: the x.y.z location of the game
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
             | kills: the amount of kills the player caused in the last/current game
             | hits: the amount of times the player hit other players in the last/current game
             | damage: the amount of times the player was hit in the last/current game
 item        | _none_: a basic description of the item
             | material: The items material type
             | amount: item stacks quantity
 block       | _none_: same as material
             | material: the block's material
             | x,y,z: the block's x,y and z co-ordinates

## Message lookup chart
Below is a list of every message in Bomberman and the info about that message. **All** messages have a "sender" argument which is a reference to the player who is _receiving_ the message (I know, it's kinda backwards) which is not mentioned in the table for brevity’s sake.

**THIS TABLE IS CURRENTLY A WORK IN PROGRESS AND IS NOT COMPLETE**

 YAML path              | Description                          | Parameters            | Default/English
------------------------|--------------------------------------|-----------------------|-----------------------
 format.message         | How to display a simple message      | message               | {green\|[Bomberman]} {message}
 format.heading         | How to display headings              | type, title           | {type}: {title}
 format.map             | How to display a map of values       | title, value          | {gold\|{title}:} {value} 
 format.list            | How to display a list of values      | value                 | * {value}
 word.game              | The word "game"                      | _none_                | Game
 word.arena             | The word "arena"                     | _none_                | Arena
 word.help              | The word "help"                      | _none_                | Help
 word.list              | The word "list"                      | _none_                | List
 word.info              | The word "info"                      | _none_                | Info
 word.description       | The word "description"               | _none_                | Description
 word.usage             | The word "usage"                     | _none_                | Usage
 word.extra             | The word "extra"                     | _none_                | Extra
 word.commands          | The word "commands"                  | _none_                | Commands
 word.example           | The word "example"                   | _none_                | Example
 word.true              | The word "true" or "yes"             | _none_                | true
 word.true              | The word "false" or "no"             | _none_                | false
 join.specify-game      | No game specified when joining       | _none_                | You must specify a game to join
 join.game-full         | Cannot joid due to game being full   | game                  | Game {game} is full
 join.poor-man          | Player does not have the fare        | game                  | You need {game\|fare} to join {game}
 join.player-joined     | A player as joined the game          | game, player          | {player} joined game {game}
 player.busy            | Player is busy in another state      | game (player's active game) | You're already doing something in game {game} 
 editmode.builddenied   | Player attempted to build outside of arena | game, block           | Cannot build outside while in editmode
 editmode.destroydenied | Player attempted to destroy a block outside of arena | game, block | Cannot destroy blocks outside while in editmode
 game-play.teleport-denied | Player tried to teleport in a game| game                        | {RED\|Cannot teleport while part of a game}
 game-play.hit-opponent | Player hit an oppenent               | game, attacker = sender, defender   | You hit {defender} 
 game-play.hit-suicide  | Player hit themself                  | game, attacker = defender = sender  | You hit yourself
 game-play.hit-by       | Someone hit the player               | game, attacker, defender = sender   | You were hit by {attacker}
 game-play.kill-opponent| Player killed an opponent            | game, attacker = sender, defender   | {YELLOW\|You killed {defender}}
 game-play.kill-suicide | Player killed themself               | game, attacker = sender = defender  | {RED\|You killed yourself!}
 game-play.killed-by    | Opponent killed player               | game, attacker, defender = sender   | {RED\|Killed by {attacker}}
 game-play.player-killed.players   | Alert of player's death to all players in a game | game, player | {YELLOW\|{player} is out!}
 game-play.player-killed.observers | Alert of player's death to all game's observers  | game, player | {player} died in game {game}!
 game-play.player-killed.all       | Alert of player's death to every online player   | game, player | _empty_
 game-play.player-left.players     | Alert that player left a game to game players    | game, player | {player} left
 game-play.player-left.observers   | Alert that player left a game to game observers  | game, player | {player} left game {game}!
 game-play.player-left.all         | Alert that player left to all online players     | game, player | _empty_
 game-play.no-regen                | Player drank health potion in suddden death      | game         | No regen in sudden death!
 game-play.starting.players        | Game starting alert to game's players            | game, time   | Game {game} is starting in {time} seconds
 game-play.starting.observers      | as above                                         | game, time   | Game {game} is starting in {time} seconds. Type {aqua\|/bm game join {game}} to play!
 game-play.starting.all            | as above                                         | game, time   | Game {game} is starting in {time} seconds. Type {aqua\|/bm game join {game}} to play!
 game-play.count.players           | Game start count (	at 1-5,10,15,30,45... seconds)| game, time   | Game starting in {time} seconds...
 game-play.count.observers         | as above                                         | game, time   | Game starting in {time} seconds...
 game-play.count.all               | as above                                         | game, time   | _empty_
 game-play.started.players         | Game started                                     | game, time   | {YELLOW\|Game started!}
 game-play.started.observers       | as above                                         | game         | Game {game} started!
 game-play.started.all             | as above                                         | game         | Game {game} started!
 game-play.stopped-count.players   | Count down timer canceled as player left         | game, time, player | Not enough players remaining. The countdown timer has been stopped
 game-play.stopped-count.observers | as above                                         | game, time, player | _empty_
 game-play.stopped-count.all       | as above                                         | game, time, player | _empty_
 game-play.game-over.players       | Game finished                                    | game         | {YELLOW\|The game is over!}
 game-play.game-over.observers     | as above                                         | game         | Game {game} is over!
 game-play.game-over.all           | as above                                         | game         | _empty_
 suddendeath.count.players         | Sudden death count down                          | game, time   | Sudden death in {time} seconds...
 suddendeath.count.observers       | as above                                         | game, time   | _empty_
 suddendeath.count.all             | as above                                         | game, time   | _empty_
 suddendeath.start.players         | Sudden death started                             | game         | {RED\|Sudden death started!}
 suddendeath.start.observers       | as above                                         | game         | Sudden death started in {game}
 suddendeath.start.all             | as above                                         | game         | _empty_
 timeout.count.players             | Timeout countdown                                | game, time   | Time out in {time} seconds...
 timeout.count.observers           | as above                                         | game, time   | _empty_                     
 timeout.count.all                 | as above                                         | game, time   | _empty_                      
 timeout.start.players             | Max game time reached                            | game         | Game timed out!
 timeout.start.observers           | as above                                         | game         | Game {game} timed out!
 timeout.start.all                 | as above                                         | game         | _empty_
 score.display                     | How to display the a player's score              | game, player | {player}: {player\|lives} lives, {player\|kills} kills and {player\|deaths} deaths
 score.anounce                     | Title to give to the scores anoucement           | game         | The winners are:
 score.see-score                   | Message to tell players they can view the scores | game         | Type {AQUA\|/bm game scores {game}} to see scores
 command.deny-permission           | Permission to use command denied                 | command      | {RED\|You do not have permission to use /{command\|path}!}
 command.incorrect-usage           | Usage was wrong                                  | command, attempt (a string of only the arguments they typed) | {RED\|Incorrect usage: {command\|usage}}
 command.unknown-command           | Unknown sub command                              | command, attempt | {RED\|Unknown command: {attempt}}
 command.must-be-player            | The sender must be a player                      | command          | You must be a player
 command.invalid-number            | The number typed is not a number                 | command, number  | {number} is not a valid number
 command.invalid-player            | The player is not online                         | command, player  | Cannot find {player}


## Default/english lang file

<pre>
format:
  message: '{green|[Bomberman]} {message}'
  heading: '{yellow|--------} {type}: {title} {yellow|---------------}'
  map: '{gold|{title}:} {value}'
  list: ' {gold|*} {value}'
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
join:
  specify-game: You must specify a game to join
  game-full: Game {game} is full
  poor-man: You need {game|fare} to join {game}
  player-joined: '{player} joined game {game}'
player:
  busy: You're already doing something in game {game}
editmode:
  builddenied: Cannot build outside while in editmode
  destroydenied: Cannot destroy blocks outside while in editmode
game-play:
  teleport-denied: '{RED|Cannot teleport while part of a game}'
  hit-opponent: You hit {defender}
  hit-suicide: You hit yourself
  hit-by: You were hit by {attacker}
  kill-opponent: '{YELLOW|You killed {defender}}'
  kill-suicide: '{RED|You killed yourself!}'
  killed-by: '{RED|Killed by {attacker}}'
  player-killed:
    players: '{player} is out!'
    observers: '{yellow|{player} died in game {game}!}'
    all: ''
  player-left:
    players: '{player} left'
    observers: '{player} left game {game}!'
    all: ''
  no-regen: No regen in sudden death!
  starting:
    players: Game {game} is starting soon
    observers: Game {game} is starting soon. Type {aqua|/bm game join {game}} to play!
    all: Game {game} is starting soon. Type {aqua|/bm game join {game}} to play!
  count:
    players: Game starting in {time} seconds...
    observers: Game starting in {time} seconds...
    all: ''
  started:
    players: '{YELLOW|Game started!}'
    observers: Game {game} started!
    all: Game {game} started!
  stopped-count:
    players: Not enough players remaining. The countdown timer has been stopped
    observers: ''
    all: ''
  game-over:
    players: '{YELLOW|The game is over!}'
    observers: Game {game} is over!
    all: ''
suddendeath:
  count:
    players: Sudden death in {time} seconds...
    observers: ''
    all: ''
  start:
    players: '{RED|Sudden death started!}'
    observers: Sudden death started in {game}
    all: ''
timeout:
  count:
    players: Time out in {time} seconds...
    observers: ''
    all: ''
  start:
    players: Game timed out!
    observers: Game {game} timed out!
    all: ''
score:
  display: ' {player}: {stats|kills} kills, {stats|deaths} deaths'
  anounce: 'The winners are:'
  see-score: ''
scores:
  winners: ' {gold|{place}:} {player}'
command:
  deny-permission: '{RED|You do not have permission to use /{command}!}'
  incorrect-usage: '{RED|Incorrect usage: {command|usage}}'
  unknown-command: '{RED|Unknown command: {attempt}}'
  must-be-player: You must be a player
  invalid-number: '{number} is not a valid number'
  invalid-player: Cannot find {player}
  invalid-matierial: Unknown material {material}
  invalid-arena: Arena {arena} does not exist
  invalid-game: Game {game} not found
  bomberman:
    description: Main command for Bomberman
  help:
    name: help
    descripion: Help for the selected command
    usage: /{command|path} <command>
    example: /{command|path} game set fare
    extra: Shortcut is to put '?' after a command
  arena:
    name: arena
    description: Arena management commands
  arenalist:
    name: list
    description: List available arena types
    usage: /{command|path}
    example: ''
    extra: ''
    no-arena: No arenas
  arenacreate:
    name: create
    description: Create a new arena type for games to use
    usage: /{command|path} <arena>
    example: /{command|path} redPuddingArena
    extra: Look at the arena when using. Natural blocks are ignored when detecting structures
    started: Arena {arena} is being created... (it may take a while)
    notarget: You must look at a block
    too-big: Max build size exceeded! {maxstructuresize} blocks maximum. Creation cancelled
    very-small: Structure is only a single block! Were you looking at a natural block?
  areacreate:
    success: Arena {arena} created
  arenadelete:
    name: delete
    description: Deletes an arena permanently
    usage: /{command|path} <arena>
    example: ''
    extra: Only works if arena is not used by a game
    success: Arena {arena} successfully deleted
    arena-used: Cannot delete arena {arena} since it is being used by game {game}
    error: Error deleting file {file}
  arenaedit:
    name: edit
    description: Edit a game's arena
    usage: /{command|path} <game> <save|discard|ignore> (leave blank to start edit mode)
    example: ''
    extra: Editting a game's arena effects {RED|all} games using the same arena
    save: save
    discard: discard
    ignore: ignore
    started: Editting arena {arena} through game {game}
    already-started: You're already editting {game}
    changes-saved: Changes saved
    specify-game: You must specify a game
    prompt-start: Edit mode needs to be started first
    changes-removed: Changes removed
    changes-ignored: Edit mode quit
  force:
    name: force
    description: Force actions on a game
  reset:
    name: reset
    description: Forcibly reset a game to its starting point
    usage: /{command|path} <game>
    example: ''
    extra: ''
    started: Game {game} resetting
    finished: Game {game} reset
  start:
    name: start
    description: Forcibly start a game
    usage: /{command|path} <game>
    example: ''
    extra: ''
    already-started: Game {game} already started
    success: Game {game} starting...
    more-players: There needs to be {game|minplayers} players
  stop:
    name: stop
    description: Forcibly stop a game
    usage: /{command|path} <game>
    example: ''
    extra: ''
    not-started: Game {game} hasn't started
    success: Game {game} stopped
  setarena:
    name: arena
    description: Change a game's arena
    usage: /{command|path} <game> <arena>
    example: ''
    extra: ''
    game-in-progress: Game {game} in progress. Cannot change arena
    started: '{game}''s arena is switching from {arena1} to {arena2} '
    success: '{game}''s arena changed'
  autostart:
    name: autostart
    description: Set if the game should autostart
    usage: /{game} <game> <true|false>
    example: ''
    extra: ''
    enabled: Autostart enabled in game {game}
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
    playing: Playing
    waiting: Waiting
    game-format: ''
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
    in-progress: '{switch|{game|playing}|true|In progress|Waiting}'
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
    fare-result: '{switch|{game|fare|amount}|0|no fee|{game|fare}}'
    prize: Prize
    prize-result: '{switch|{game|prize|amount}|0|No prize|{game|prize}}'
    has-pot: Has pot
    has-pot-result: '{game|haspot}'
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
</pre>