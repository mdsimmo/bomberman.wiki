Almost all messages and command names in Bomberman are fully customisable to suit whatever language/preferences your sever uses. This page details how to create your own translation.

**Note: Localisation is only possible in v0.1.0 and up**

# Grab a pre translated translation
There are a large amount of phrases in bomberman (384 at the time of writing) so help yourself out by grabbing a pre-translated file. You can find them in bomberman's bukkit's [localisation page](http://dev.bukkit.org/bukkit-plugins/bomberman/localization/) (currently has French and German translations).

To use the translations on bukkit, you must:

1. Export the translation in **"lua table additions"** format. Any other format won't work!
2. Copy the exported text into a file in the bomberman plugin directory. Any file name is fine, eg frenchlua.txt
3. Run the command: <code>/bm language fromlua &lt;luaFilename&gt; &lt;newLanguageName&gt;</code>. You can call your language whatever you want. Example command: <code>/bm language fromlua frenchlua.txt french</code>
4. Back in Bomberman's plugin folder, a file named "newLanguageName.lang" (or "french.lang" in the example) should have been created. Open that and make sure it contains all the translations. 
5. A reload of the server will be needed if you have overwritten an existing language.
6. You can now delete the lua file (it you want to).
7. Configure your server's language (see section below)

If you've fully (or mostly) translated bomberman into your own language, then please uploaded to bukkit:

1. Run the command <code>/bm language tolua &lt;language&gt; &lt;luaFilename&gt;</code> from the console. For example: <code>/bm language tolua french &lt;frenchlua.txt&gt;</code>
2. Open the newly created file called "luaFileName" ("frenchlua.txt" in the example) and copy everything inside it
3. On bomberman's bukkit's localisation page, go to "import"
4. Paste in the data and click import. Make sure the format is in "additive lua dictionary-style table"

# Configuring your Language
Once you've gotten your language made, you then need to tell Bomberman to use it. There are two ways to do this:

## For a single player

1. In the game, run <code>/bm language set &lt;language&gt;</code>

This will set the language for the player that ran the command. The setting will be lost when the server reloads. Any player can change their own language whenever they want.

## For the entire server

1. Open up Bomberman's config folder (located at "plugins/Bomberman/config.yml")
2. Find the property "language-default" (it's generally at the end of the file)
3. Set the value to your language (e.g. 'french' in the above example)

# Make your own language
Bomberman tries to make writing new languages as easy as possible. The rest of this document shows how to make your own language. It is often helpful to start with the full English file provided [here](https://github.com/mdsimmo/Bomberman/blob/master/src/main/resources/english.lang). You can also have the file auto generate by running the command: <code>/bm language newlang &lt;language&gt;</code>. Once you've finished translating, please help others out by uploading your localisation file (see the "Grab a pre translated translation" section above).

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

"English" is the language that is built into bomberman code. If you wish to override some of the messages, you can create an "english.lang" file and override the built-in messages. Note: If you do this, do NOT put "english" as the backup language as it would cause a circular loop. 

## Message syntax
Bomberman uses it's own little syntax for ease of writing messages.

### Colors
Messages can be colored like so:

    {Green|My message is {Blue|multi} color}

You can also apply formatting codes like so:

    {Green|{Bold|I'm big and green!}}

Note that this is much better than using the [Minecraft formatting codes](http://minecraft.gamepedia.com/Formatting_codes) as it starts and ends colors and formats in the right places. Minecraft color codes also reset format codes; the Bomberman color scheme will ensure that everything inside the braces is what you said it is. Also, messages embedded into other messages will be formatted correctly. The color values must match (case insensitively) to the values specified in [Bukkit code](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/ChatColor.html).

If you have an outer message that is formatting an inner message in an undesired color/style, then you can use the reset code. This will remove all traces of the outer formatting for the duration of the brace. For example:

    {Green|{Bold|Blue and ugly - {reset|No formatting here}}} 

### Equations
Equations are easy to implement. The syntax is as follows:

    {=|equation}

The equation parser uses [exp4j](http://projects.congrace.de/exp4j/index.html), so anything that it understands the equation parser will understand - which is most basic operations/functions. Bomberman has also added the "sign(n)" function (which returns -1, 0 or 1 for negative, 0 or positive numbers respectively).

For example: <code>5+6={=|5+6}</code> will display as <code>5+6=11</code>

### Switch clause
The switch statement can be used similar to a large if statement. It's syntax is:

    {switch|value|test1|result1|...|testn|resultn|default}

This is much the same as the pseudo code:
```
    if value == test1:
      return result1
    ...
    elsif value == testn:
      return resultn
    else
      return default
```
The comparison is a string comparison, so, "10.0" is **not** equal to "10" or "1e1" (this is a flaw which will get fixed in a future update). Also, **switch statements must have a default argument**.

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
 payment     | _none_: a basic description of the payment
             | ptype: The payment type. One of nothing, item, pot, economy or xp
             | amount: the size of the payment (not included on nothing and pot types)
             | type: the item material (only for item type)
 block       | _none_: same as material
             | material: the block's material
             | x,y,z: the block's x,y and z co-ordinates

## Default/english lang file

The default English language file has been moved to the [resource folder](https://github.com/mdsimmo/Bomberman/blob/master/src/main/resources/english.lang). You can auto generate the English file by running <code>/bm language newlang &lt;language&gt;</code>