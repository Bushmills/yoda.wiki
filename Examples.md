Yoda code is very close to Forth code, close enough that it may be hard to spot the differences.
A handful of examples to demonstrate similarities (and differences) follow:

### section tools
Here are two memory dump utilities which should need only most minor modifications to also compile
with many Forths:

* [memory dump 1](https://github.com/Bushmills/yoda/blob/main/lib/tools/dump): byte sized hex output with character dump.
    This dump utility produces output with a look you're probably quite familiar with:
![hex dump screenshot](http://snap.scarydevilmonastery.net/github/1641730405154866116d.png)


* [memory dump 2](https://github.com/Bushmills/yoda/blob/main/lib/tools/wdump): cell sized hex output, no character dump.
    Width of hex output is automatically adjusted to varying cell bit width which can be set to any values between
    8 and 63 in yoda.conf, no need for multiples of 8.
![wdump screenshot](http://snap.scarydevilmonastery.net/github/1641730745526669803d.png)

These wouldn't work unmodified in standards conforming Forths because of pictured number conversion. that's the
`<# ... #>` sequences, expecting only single length numbers.  `<#` would need redefinition in Forth to generate
functional code (and probably break future words using it).

There's also the use of >>, which is merely an alias of rshift, and the constant bits, which would be"cell 3 lshift".
Both are trifles to add to Forth, and no standards breakers.

### section demos
Hardly any language introduced doesn't come with a very inefficient recursive implementation calculating a
fibonacci number by recursing twice into itself and adding the two results. Given the omnipresence of example
code for that demo, yoda is almost required to come with its own version of it:  
[inefficient recursive
fibonacci](https://github.com/Bushmills/yoda/blob/main/demo/fibo) The first definition, fibo, implements it, with
comments showing syntactical correspondence with what you may be more familiar with. Forth would generally lack
the "lest" flow control construct, but shouldn't pose problems to add it. "lest" is a conditional exit, the
functional equivalent to "0= ?exit" when compiled into a word, and doing the equivalent of "0= if 0 parse 2drop then",
ignoring rest of input line, when used in interpretative mode.

### section toys
[Conway's Game of Life](https://github.com/Bushmills/yoda/blob/main/demo/gol) Originally coded as a benchmark,
this was ported to yoda for the same purpose, allowing a rough performance comparison, and now published
following a request for some yoda demonstration code at a time when there wasn't much of it.  
![Conway's Game of Life screenshot](http://snap.scarydevilmonastery.net/github/1641733656632906681d.png)

Porting this back to Forth is feasible, but not trivial. Reason is that I "tweaked" this version a tiny bit,
taking advantage of a few aspects of yoda to remove a few words originally meant to generalise this code,
foremost that a yoda cell holds one integer. I also use yoda's string stack for output, but, on the up side,
added the "table" defining word - other versions don't, as its use would often introduce a small but measurable
performance hitch. Not so with yoda, generated code is identical with pedestrian code
( `create ...  value , value ,`  and later  `cells table + @` ), therfore no performance loss but slighly increased
readability.  
Meant to compare performance is also the reason for the complete lack of any dynamic optimisation
scheme which takes arena contents into account - I want to compare platforms, not different Life patterns.  
(while I get a throughput of about 275,000,000 cells per second on my notebook computer with native code
compiled from this Game of Life implementation, yoda tops out at about 2500, which is a factor of more than
100,000 times slower than compiled native code).  
Original motivation for chosing Conway's Game of Life was the idea to try an implementation on a board which
has coprocessor support for pixel convolutions (as result of having a [Kendryte K210 SOC](https://github.com/kendryte)
on board), allowing evaluation of Life with hardware support, and having a software-only reference.

### demonstration of "instant resolving" in action  
moved to [Topics and HowTo -> Forward Refs](https://github.com/Bushmills/yoda/wiki/Forwardrefs)

### compiler output
Here a word `.hex` is compiled by interactively entering it, then tried, and finally the generated function is printed.
Never mind that most of the functionality of `.hex` is already covered by `.` which could have been reused here.  
Green text is input, white text is yoda output.  
`#>type` is not a typo: number conversion takes place on string stack, `#>type` circumvents unpacking the string to
memory where `type` could output it character by character, by outputting top string stack item directly. Possibly
one of the first things peepholing may be able to catch.  
![example compiler output](http://snap.scarydevilmonastery.net/github/1642034890690052874d.png)

### yoda acrobatics
Some techniques allows by yoda may have no direct equivalents in Forth.  
Here's an example, taken from a library file from the screen category. The function it implements is
very simple:  determine screen size.  
Conveniently these values are already stored in environment variables, so what can be simpler than reading the values of two variables and push them to stack?  
Right. here we go:  
[screensize library](https://github.com/Bushmills/yoda/blob/main/lib/screen/screensize)

diassembling screensize shows:  
![disassembly of screensize](http://snap.scarydevilmonastery.net/github/1643420513378012000d.png)

So what happened between these two?  
`create columns ( -- u )     "$COLUMNS" push        inline`  seems to be clear:  
`$COLUMNS` is the variable with its contents pushed. The `push` takes care of that.  
`lines` differs from `columns` only by variable name, therefore the same will apply.  

`"$COLUMNS"` is pushed to string stack, but without the double quotes. So it will sit
on the stack as string `$COLUMNS`  
That's the first thing `push` is taking care of: It puts double quotes around `$COLUMNS`, because bash likes its assignments to be double quoted.  

Next line pushes the stack push instructions as string to string stack. Because join$ wants them in different order, they are swapped first.  
After `join$` will those two operation components be merged to one single string stack item:  
`s[++sp]="$COLUMNS"`  
which is exactly the instruction we want `columns` to perform.  
That's what `use$` takes care of. It generates a bash function with top string stack item contents as
function body, and associates `columns` with that functions such that when `columns` is executed, that function is called.  
The final `transient` instructs yoda to forget `push` at the end of the file. It will have done its job by then, and isn't needed any longer.

`: push`  ( $1 -- )  
      `quote$`                        \ put double quotes around variable name  
      `"s[++sp]=" swap$ join$`        \ prepend stack push operation  
      `use$  ;   transient`           \ set instruction as run time semantics  

Because `columns` and `lines` are marked as `inline` words, no calls to them will be compiled. Instead will their code bodies be inserted into the word which compiles them. Here this is `screensize`, and the reason why it contains those two push operations.

`columns` and `lines` can be defined such that they don't need or use a transient helper word such as `push`, but generated code will be less efficient (if it is allowed to speak of "efficient" with a bash script executing).
