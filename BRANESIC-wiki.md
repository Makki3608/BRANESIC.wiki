# BRANESIC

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

### The cost of Plus

<p>So, as you might know, Branefuck has #commands# for multplying, dividing and modulo-iing 2 numbers, meaning ou can do those things at O(1) speed. Arbitrary addition or subtraction however, has to be done using something like `[->+<]`. This means adding and subtracting is O(n). This wouldn't be a problem, if it wasn't for the fact that Add statues have an ( i think ) 10.000 instruction limit. This is why when making the functions and symbols I tried to avoid add/sub-ing. This means that all of the symbols that compare 2 numbers can't take in values less than 1. Cus of the way I made those. Also you should be mindfull when adding/subtracting.</p>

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
- ","-Commands in arguments NEED TO BE written with upside-down commas. ( `` `g:player_y' `` ) ( ''' and '`' are both considered upside-down commas )
- The destination must be either a variable or "VOID".
  - The language is case-insensitive, so you don't have to write void in ALL CAPS. I just think it looks cool.

### "#" Actions

- Just the ["#"-Commands](https://github.com/skirlez/void-stranger-endless-void/wiki/Branefuck#the--command-1) found in base Branefuck.
- Keep in mind, the order of the arguments is reversed.
  - In branefuck, 15/5 is `+5>+15#div#`. In BRANESIC it's `15, 5, #div# -> {}`
  - Ex: `4, 2, 1, #set_tile# -> VOID` ( Sets the tile at x=4, y=2 as a white tile )

### Functions

- Custom functions defined in bnf_dictionary.py.
- Basically the same as "#"-Commands, they just represent custom BNF code.
- Written with Exclamation-Marks. 
  - Ex: `x, 5, !foobar! -> y`
- Currently there aren't many. You can find a list of them in bnf_dictionary.py. 

| Function | Syntax | Description |
| ------ | ----- | ------ |
| !rgb! | `r, g, b, !rgb! -> dec` | Converts rgb values to long/decimal color, the format used by Endless Void. |
| !reset_palette! | `!reset_palette! -> VOID` | Sets the palette to gray. |
| !save! | `foo, !save! -> VOID` | Writes the value of `foo` to the one and only [persistent](https://github.com/skirlez/void-stranger-endless-void/wiki/Branefuck#persistent-and-temporary-memory) slot. I'm thinking about chinging this system. |
| !load! | `!load! -> foo` | Loads and returns the value from the one and only persistent slot. |
| !pass! | `a, !pass! -> b` | Sets b to a |

### Symbol Actions 

- More natural than Functions. These let you write as you are used to.
  - Ex: Instead of `64, 8, #div# -> foo`, you can write `64 / 8 -> foo`
- They all take exactly 2 arguments ( Except for `not`, you can write `not x -> x`)
- These actually convert to !functions!

| Symbol | Syntax          | Description | Note   |
| :-----:|:------          | :---------- | :----- |
| +      | `a + b -> c`    | [Plus](https://en.wikipedia.org/wiki/Plus_(German_supermarket)) | |
| -      | `a + b -> c`    | [Minus](https://en.wikipedia.org/w/index.php?title=Talk:Minus&action=edit&redlink=1) | |
| /      | `a / b -> c`    | [Division Without Remainder](https://www.google.com/url?sa=t&source=web&rct=j&url=https%3A%2F%2Fworksheets4free.com%2Ffree-2-digit-division-worksheet-no-remainder%2F&ved=0CBYQjRxqFwoTCLC6k8q16pIDFQAAAAAdAAAAABAH&opi=89978449) | b can't be 0 |
| *      | `a * b -> c`    | [Multiplication](https://en.wikipedia.org/wiki/Multiplication) | |
| %      | `a % b -> c`    | [Modulus](https://en.wikipedia.org/wiki/Modulus_(gastropod)) | b can't be 0 |
| ==     | `a == b -> c`   | [Is equal ?](https://en.wikipedia.org/wiki/Equality_(mathematics)) | Can't handle values <1. See "Cost of Plus" |
| !=     | `a != b -> c`   | [Is not equal ?](https://en.wikipedia.org/wiki/Inequality_(mathematics)) | ... |
| <      | `a < b`         | [Is a less than b ?](https://www.google.com/search?q=find+it+yourself)| ... |
| >      | `a > b`         | [Is b less than a ?](https://www.google.com/search?q=find+it+yourself)| ... |
| <=     | `a <= b`        | [Is a less than or equal to b ?](https://www.google.com/search?q=find+it+yourself)| ... |
| >=     | `a >= b -> c`   | [Is a greater than or equal to b ?](https://www.google.com/search?q=find+it+yourself) | Can't handle values <1. See "Cost of Plus" | 
| ?z     | `a ?z b -> c`   | [Returns 1 if either is 0. Returns 2 if both. Returns 0 of none are 0.](https://www.google.com/search?q=you+wont) | |
| not    | `not a -> c`    | [Returns 1 if a is 0. Otherwise returns 0](https://en.wikipedia.org/wiki/Knot_(disambiguation)) | |
| nand   | `a nand b -> c` | [Returns 1 unless both a and b are non-zero](https://www.google.com/search?q=sand) | |
| &&     | `a && b -> c`   | [Returns 1 if both a and b are non-zero](https://youtu.be/pLJ85XExZtQ?si=FediAJaCxfFL_NYH)| |
| &#124;&#124;     | `a `&#124;&#124;` b -> c` | [Returns 1 if either a or b or both are non-zero](https://en.wikipedia.org/wiki/O.A.R.) | |
| ^      | `a ^ b -> c`    | [a to the power of b](https://en.wikipedia.org/wiki/POW-R) | |

## Round Brackets 

- Round brackets let you feed the output of an action into another action, without the need for an intermediary variable.
- They do this by actually creating an intermediary variable.
  - Ex:

```
  #You can write:
  (`g:level_time` / 60), #show# -> VOID
  
  #And it becomes:
  `g:level_time` / 60 -> RESERVE0
  RESERVE0, #show# -> VOID
```
- You can nest them however much you like, just rememeber to set `<r=>` !
  - Ex: `((3-((x^y)%2))+(0, 13, p, !foobar!)), #show# -> VOID` is okay. You just need to make sure r is at least 5.
  


## Logic

### If

`if {condition}`
- Must be matched by an `End`.
- Every Action between the `If` and the Next `End` only happens [if](https://en.wikipedia.org/wiki/If_(Mindless_Self_Indulgence_album)) {condition} is non-zero.
- Accepts Round Brackets
- Note that many conditional operators break with numbers less than 1 ( See Cost of Plus ). Please find workarrounds. 
  - Ex ( Smites the player if they are on the top row. ):

```
<r=2>
if ((`g:player_y`+1)==1)
    `g:player_x`, `g:player_y`, 8, #set_tile# -> VOID
    !boom! -> VOID 
end
```

### Else
`Else`
- Needs to be matched by an `End`
- `Else` is actually an if statement !
- If there's an `Else`, Every `If` statement will save it's Condition to the `ELSERESERVE` variable.
- An `Else` statement actually becomes:

```
not ELSERESRVE -> ELSERERVE
if ELSERESERVE
``` 
- Isn't that cool ?

### While

*Comming soon ( tm )*

### Elif 

*Comming soon ( tm )*
<small>(But will be self-explanitory )</small>

### Exit

- Just a way of saying "."
- You should probably write a function instead.

### End

Explained above