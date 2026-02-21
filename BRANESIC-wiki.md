# BRANESIC

lorem ipsum

## Basics

- The file extension is ".brans". This has no consequence, I just think that's neat.
- The language is case-insensitive.
- All whitspaces are ignored.
  -Meaning FOOBAR, FoOBaR, F     o        obar, all get read as "foobar".
- Lines are separated by line breaks. No need for semicolons.
- "#" and all following characters in a line are ignored. Use this for comments.
- Start the program by defining Parameters. ( see below )
- Then initialise your Variables. ( see below )
- Now, you can execute Actions ( see )

### Structure - What the 'tape' that you don't have to think about looks like.

- Cell 0 is always = 0
- Then there are the cells with Variables in them.
- And then there is the Workspace.
  - You always return to the first cell of Workspace after finishing an action.
  - The first cell of Workspace is a Sacred Place. 

## Parameters

`<_=x>`, where _ is a the sign of the Parameter and x the desired value.
Currently, the parameters you can set are:

### r, "reserve"

Sets the number of reserve variables ( see below )

### w, "workspace size"

Sets the workspace size. No idea why you'd want to do that but you can.

### p, "prefix"

The code that gets added at the start. Usefull for common early-exitting. ( See bnf_dictionary.py )

## Variables

`var {name} = {initialisation}`

- Initialisation defines its initial value. It can either be an intiger or a [","-Command](https://github.com/skirlez/void-stranger-endless-void/wiki/Branefuck#the--command)
- ","-Commands in Initialisations CAN be written with upside-down commas. ( "`" )
- Stores a single 64-bit signed intiger.
- Can be later overwritten by an action.

## Actions

`{arg_a}, ... {arg_z}, !function! -> {destination}` ( Notice the "," after the last argument )
- Arguments can be either intigers, variable names or [","-Commands](https://github.com/skirlez/void-stranger-endless-void/wiki/Branefuck#the--command)
- ","-Commands in arguments NEED TO BE written with upside-down commas. ( `` `g:player_y` `` )
- The destination must be either a variable or "VOID".
  - The language is case-insensitive, so you don't have to write void in ALL CAPS. I just think it looks cool.

### "#" Actions

- Just the ["#"-Commands](https://github.com/skirlez/void-stranger-endless-void/wiki/Branefuck#the--command-1) found in base Branefuck.
- Keep in mind, the order of the arguments is reversed.
  - In branefuck, 15/5 is `+5>+15#div#`. In BRANESIC it's `15, 5, #div# -> {}`
  - Ex: `4, 2, 1, #set_tile# -> VOID` ( Sets the tile at x=4, y=2 as a white tile )
- *Currently they don't return anyhting, tho I think ill fix that today.*

### Functions

- Custom functions defined in bnf_dictionary.py.
- Basically the same as "#"-Commands, they just represent custom BNF code.
- Written with Exclamation-Marks. 
  - Ex: `x, 5, !foobar! -> y`
- Currently there aren't many. You can find a list of them in bnf_dictionary.py. 

| Function | Syntax | Explanation |
| ------ | ----- | ------ |
| !rgb! | `r, g, b, !rgb! -> dec` | Converts rgb values to long/decimal color, the format used by Endless Void. |
| !reset_palette! | `!reset_palette! -> VOID` | Sets the palette to gray. |
| !save! | `foo, !save! -> VOID` | Writes the value of `foo` to the one and only [persistent](https://github.com/skirlez/void-stranger-endless-void/wiki/Branefuck#persistent-and-temporary-memory) slot. I'm thinking about chinging this system. |
| !load! | `!load! -> foo` | Loads and returns the value from the one and only persistent slot. |

### Symbol Actions 

- More natural than Functions. These let you write as you are used to.
  - Ex: Instead of `64, 8, #div# -> foo`, you can write `64 / 8 -> foo`
- They all take exactly 2 arguments ( Except for `not`, you can write `not x -> x`)
- These actually convert to !functions!
- Find a full list of them in bnf_dictionary.py. I belive most of them are self-explanitory ( +, &&, ^, etc ). Here are those that aren't

## Round Brackets 

## Logic


