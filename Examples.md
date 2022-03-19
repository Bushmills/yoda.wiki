Yoda code is very close to Forth code, close enough that it may be hard to spot the differences.
A handful of examples to demonstrate similarities (and differences) follow:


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
[Conway's Game of Life](https://github.com/Bushmills/yoda/blob/main/demo/gol) Originally coded
as a benchmark, this was ported to yoda for the same purpose, allowing a rough performance
comparison, and now published following a request for some yoda demonstration code at a time
when there wasn't much of it.  

Porting this back to Forth is feasible, but not trivial. Reason is that I "tweaked" this version
a tiny bit, taking advantage of a few aspects of yoda to remove a few words originally meant to generalise this code, foremost that a yoda cell holds one integer. I also use yoda's string stack
for output, but, on the up side, added the "table" defining word - other versions don't, as its
use would often introduce a small but measurable performance hitch. Not so with yoda, generated
code is identical with pedestrian code ( `create ...  value , value ,`  and later  
`cells table + @` ), therefore no performance loss but slightly increased readability.  

Meant to compare performance is also the reason for the complete lack of any dynamic optimisation
scheme which takes arena contents into account - I want to compare platforms, not different Life patterns.  
(while I get a throughput of about 275,000,000 cells per second on my notebook computer with
native code compiled from this Game of Life implementation, yoda tops out at about 2500, which
is a factor of more than 100,000 times slower than compiled native code).  
Original motivation for choosing Conway's Game of Life was the idea to try an implementation on a board which has coprocessor support for pixel convolutions (as result of having a [Kendryte K210 SOC](https://github.com/kendryte) on board), allowing evaluation of Life with hardware support, and having a software-only reference.

    ### code generation example

    : .chars ( u -- )  2 times 'a' + emit  ;
     ok

    : foo  4 times cr 3 times i j .chars space  ;
     ok

    foo
    dc db da 
    cc cb ca 
    bc bb ba 
    ac ab aa  ok

    see foo
    yoda_1460 () 
    { 
        ((s[++sp]=4));
        ((r[++rp]=i));
        for ((i=s[sp--]; i--; 1))
        do
            printf "\n";
            ((s[++sp]=3));
            ((r[++rp]=i));
            for ((i=s[sp--]; i--; 1))
            do
                ((s[++sp]=i));
                ((s[++sp]=r[rp]));
                .chars
                printf " ";
            done;
            ((i=r[rp--]));
        done;
        ((i=r[rp--]))
    }
     ok
