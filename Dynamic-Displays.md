Bomberman supports the creation of Join Signs and Holograms by exposing data through the [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) plugin. Some recommended plugins are [Holographic Extension](https://www.spigotmc.org/resources/holographicextension.18461/) and [SignLink](https://www.spigotmc.org/resources/signlink.39593/)

Two placeholder variables exist in the format of:
* `%bomberman_info_<game>_<stat>%`
  * `<game>` is name of game
  * `<stat>` is any [[game's localization parameter|Localisation#sub-argument-lookup-chart]]
* `%bomberman_msg_<msg>%`
  *  `<msg>` is a custom [[localization message|Localisation]]
  * The message has two variables passed into it:
    * `{games}`: a list of all active games
    * `{player}`: the PlaceholderAPI reference player (if existing)

Example placeholder usage:
* `%bomberman_info_mygame_players%/%bomberman_info_mygame_spawns%`
* `%bomberman_msg_{games|get|mygame|{!it|players}/{!it|spawns}}%`
