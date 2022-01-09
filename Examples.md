Yoda code is very close to Forth code, close enough that it may be hard to spot the differences.  

Here are two memory dump utilities which should need only most minor modifications to also compile
with many Forths:

* [memory dump 1](https://github.com/Bushmills/yoda/blob/main/lib/dump): byte sized hex output with character dump.
    This dump utility produces output with a look you're probably quite familiar with:
![hex dump screenshot](http://snap.scarydevilmonastery.net/1641730405154866116d.png)


* [memory dump 2](https://github.com/Bushmills/yoda/blob/main/lib/wdump): cell sized hex output, no character dump.
    Width of hex output is automatically adjusted to varying cell bit width which can be set to any values between
    8 and 63 in yoda.conf, no need for multiples of 8.
![wdump screenshot](http://snap.scarydevilmonastery.net/1641730745526669803d.png)

These wouldn't work unmodified in standards conforming Forths because of pictured number conversion. that's the <# ... #> sequences, expecting only single length numbers.  <# would need redefinition in Forth to generate functional code (and probably break future words using it).

There's also the use of >>, which is merely an alias of rshift, and the constant bits, which would be"cell 3 lshift". Both are trifles to add to Forth, and no standards breakers.
