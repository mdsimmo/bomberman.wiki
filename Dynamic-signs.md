**Warning: This feature is experimental and will likely change behaviour**

Dynamic signs let's signs be updated with info about a game. This allows server owners to make signs that show (for example) the amount of players currently in a game.

# Usage

Dynamic signs works by adding a "message" to a _single_ line of a sign. The message is then updated every second. The message is the same format that is used in [localisation messages](https://github.com/mdsimmo/Bomberman/wiki/Localisation#message-syntax). Messages only have a <code>game</code> argument; they do not have the <code>sender</code> argument.

1. Place a sign somewhere
2. Type <code>/bm sign dynamic &lt;game&gt; &lt;line&gt; &lt;message&gt;</code>. Line numbers are from 0 to 3.
3. Right click on a sign. Clicking on a block other than a sign will cancel the action

Here's an example command that you could use:

<code>/bm sign dynamic add mygamename 2 {game|players}/{game|maxplayers} joined</code>

That will display on the second from bottom line of a sign as something like:

<code>2/4 joined</code>

# Useful tips

## Making multiple lines of the same sign dynamic

If you want multiple lines of the same sign to update dynamically, then simply run the command multiple times with different line numbers.

## Changing/deleting a line

To change a line, simply run the command again with the new text. The old dynamic text will be destroyed. 

To delete a line, run the command again but set the text to <code>[delete]</code> (with the square brackets). The line on the sign will become empty.