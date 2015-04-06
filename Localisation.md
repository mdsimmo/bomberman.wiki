**This functionality is for the next (unreleased) release**

Almost all messages and command names in Bomberman are fully customisable to suit whatever language/preferences your sever uses. This page details how to create your own translation.

## Set up
To create a translation, create a new text file in the /plugins/bomberman/ directory. For Bomberman to find the file, the file needs to end in ".lang". Language files use a [YAML syntax](http://en.wikipedia.org/wiki/YAML). Here is an example language file:

    # Specify the backup language (optional)
    language-default: english
    format:
      message: {message}
      heading: ====== {title} ======
    word:
      commands: Sub commands

## Message syntax
Bomberman uses it's own little syntax for ease of writing messages.

### Colors
Messages can be colored like so:

    {Green|my message is {Blue|multi} color }

Note that this is much better than the [formatting codes](http://minecraft.gamepedia.com/Formatting_codes) in Minecraft as it starts and ends colors in the right places. Also, messages embedded into other messages will be formatted correctly. The color values must match (case insensitively) to the values specified in [Bukkit code](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/ChatColor.html).

### Arguments
Many of the messages will have arguments passed to them. A message can use that argument like so:

    The value of 'value' is: {value}

"{value}" will then be replaced with whatever "value" was. You can embed arguments into colors as well

    The value of 'value' is {aqua|{value}}

Some arguments (see below) take sub arguments which can be specified with the '|' symbol:

    The game has {game|players} players

#### Sub argument lookup chart

**Note: Some of these are not yet implemented**

 Argument    |   Sub-args
-------------|------------------------
   game      | _none_: same as _name_
             | name: the game's name
             | players: the amount of players currently joined
             | minplayers: the minimum amount of players
             | maxplayers: the maximum amount of players
             | power: the amount of power a player starts with
             | bombs: the amount of tnt a player starts with
             | fare: the game's entry fare
             | prize: the game's prize
             | timeout: how long the game runs before timeout
             | suddendeath: how long the game runs before suddendeath
  arena      | _none_: same as name
             | name: the area's name
             | <x|y|z>size: the size in the x,y and z directions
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