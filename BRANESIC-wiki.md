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
- Now, you can execute Actions ( see below )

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



### Functions

### Symbol Actions 

## Round Brackets 

## Logic


