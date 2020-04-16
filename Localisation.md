Virtually every message and command name in Bomberman is fully customisable to suit whatever language/preferences your server uses.

All messages are defined in [english.yml](https://github.com/mdsimmo/Bomberman/blob/master/src/main/resources/english.yml). Write any changes in <code>plugin/Bomberman/language.yml</code>

# Message syntax
Bomberman uses it's own micro language for ease of writing messages.

Functions can be called as <code>{function|arg1|arg2|...}</code>. All functions will expand into text which can then be used by wrapping functions. It is not possible to define custom functions (yet). Available functions are described below.

Some messages have additional objects which are accessed exactly like a function. The type of the object defines what arguments can be requested of it. The objects available to each message is defined in [english.yml](https://github.com/mdsimmo/Bomberman/blob/master/src/main/resources/english.yml). The types are defined below.

Everything is case-insensitive.

Use <code>\\</code> to escape special characters. Note, yaml also uses <code>\\</code> as an escape character, so you need to use <code>\\\\</code> to get a single <code>\\</code>

## Functions

### Colors
Messages can be colored like so:

    My message is {Green|colored in {blue|{bold|many} different} colors}.

The color values must match to the values specified in [Bukkit code](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/ChatColor.html).

Note that this is much better than using the [Minecraft formatting codes](http://minecraft.gamepedia.com/Formatting_codes) as it starts and ends colors and formats in the right places. Also, messages embedded into other messages will be formatted correctly.

### Equations
Math can be performed using

    {=|equation}

Example: <code>5+6*sin(90)={=|5+6*sin(90)}</code> will display as <code>5+6=5</code>

Standard operator precedence is applied

The equation parser uses [exp4j](http://projects.congrace.de/exp4j/index.html) (they get all the credit here).

#### Operators
* <code>+</code>: plus
* <code>-</code>: minus
* <code>*</code>: Multiply
* <code>/</code>: divide
* <code>^</code>: exponential
* <code>%</code>: modulo

#### Functions
* <code>abs</code>: absolute value
* <code>acos</code>: arc cosine
* <code>asin</code>: arc sine
* <code>atan</code>: arc tangent
* <code>cbrt</code>: cubic root
* <code>ceil</code>: nearest upper integer
* <code>cos</code>: cosine
* <code>cosh</code>: hyperbolic cosine
* <code>exp</code>: exponetial (e^x)
* <code>floor</code>: nearest lower integer
* <code>log</code>: logarithm (base e)
* <code>log10</code>: logarithm (base 10)
* <code>log2</code>: logarithm (base 2)
* <code>sin</code>: sine
* <code>sinh</code>: hyperbolic sine
* <code>sqrt</code>: square root
* <code>tan</code>: tangent
* <code>tanh</code>: hyperbolic tangent
* <code>signum</code>: signum (+1 possive, -1 negative, 0 zero)
* <code>sin(theta)</code>, <code>cos(theta)</code>, <code>tan(theta)</code>: trig functions (in degrees)
* <code>signum(n)</code>: the sign of n; 1 if positive. -1 if negative. 0 if 0.

#### Constants
* <code>pi</code>, <code>π</code>: Pi (3.14...)
* <code>e</code>: Eulers number (2.718...)
* <code>φ</code>: Golden ratio (1.618...)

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
**switch statements must have a default argument**.

The comparison is a string comparison, so, "10.0" is **not** equal to "10" or "1e1".

Sometimes, multiple values should have the same result. This can be done by adding a comma between the test values. eg:

   {switch|1|0|zero|1,2|I will get chosen|default}

### Raw

<code>{raw}</code>

All messages will by default be wrapped in <code>format.message</code>. Use <code>{raw}</code> to stop this behavior.

### Heading

<code>{heading|title}</code>

Formats the contents as a header. The header format is defined by <code>format.header</code>

### Map

<code>{map|key1|value1|key2|value2|...}</code>

Formats the contents as a Key-Value set. Each key,value pair will be formatted according to <code>format.map</code>

### List

<code>{list|value1|value2|...}</code>

Formats the contents as a list. Each value will be formatted according to <code>format.map</code>

### Title

<code>{title|title|subtitle|fadeInTicks=0|stayTicks=20|fadeOutTicks=0}</code>

Displays the text as a title. Will return an empty string to containing braces.

## Object Types

Many of the messages will have arguments passed to them. A message can use that argument like so:

    The value of 'value' is: {value}

"{value}" will then be replaced with whatever "value" was. 

Some arguments take sub arguments which can be specified with the '|' symbol:

    The game has {game|players} players

You can also chain arguments together if the returned value takes further arguments

   The game is {game|schema|ysize} blocks tall

Arguments can be used in functions:

```
   The volume of {arena} is {Green|{=|{arena|xsize}*{arena|ysize}*{arena|zsize}} blocks}
```

#### Sub argument lookup chart
| Argument    |   Sub-args
|-------------|------------------------
| game        | _none_: same as `name`
|             | `name`: the game's name
|             | `schema`: the game's schematic's name
|             | `players`: the amount of players currently joined
|             | `spawns`: a list of spawn points
|             | `power`: the amount of power a player starts with
|             | `bombs`: the amount of tnt a player starts with
|             | `lives`: the amount of lives a player starts with
|             | `<x,y,z>`: the x.y.z location of the game
|             | `running`: has the game started. Either `true` or `false`
| arena       | _none_: same as `name`
|             | `name`: the area's name
|             | `<x,y,z>size`: the size in the x,y and z directions
| command     | _none_: same as `name`
|             | `name`: the name of the command
|             | `path`: the full path of the command (without leading slash)
|             | `usage`: the commands usage
|             | `description`: the commands description
| player      | _none_: same as `name`
|             | `name`: the player's name
|             | `lives`: the player's current lives left
|             | `bombs`: the player's current bombs
|             | `power`: the player's current power
| item        | _none_: same as type
|             | `type`: the block's type namespace (e.g `minecrat:dirt`)
|             | `qty`: the amount of item
| list        | _none_: same as `foreach|{item}|, `
|             | `foreach`: for every element in the list, arg2 is expanded with the element stored in `{item}`. arg3 is appended between each expansion
|             | `length`: the size of the list