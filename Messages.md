 YAML path              | Description                          | Parameters            | Default English
------------------------|--------------------------------------|-----------------------|-----------------------
 game                   | The word "game"                      | _none_                | Game
 arena                  | The word "arena"                     | _none_                | Arena
 join.specify-game      | No game specified when joining       | _none_                | You must specify a game to join
 join.game-full         | Cannot joid due to game being full   | game                  | Game {game} is full
 join.poor-man          | Player does not have the fare        | game                  | You need {game\|fare} to join {game}
 join.player-joined     | A player as joined the game          | game, player          | {player} joined game {game}
 player.busy            | Player is busy in another state      | game (player's active game) | You're already doing something in game {game} 
 editmode.builddenied   | Player attempted to build outside of arena | game, block           | Cannot build outside while in editmode
 editmode.destroydenied | Player attempted to destroy a block outside of arena | game, block | Cannot destroy blocks outside while in editmode
 game-play.teleport-denied | Player tried to teleport in a game| game                        | {RED|Cannot teleport while part of a game}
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
 