### Quick run through examples forward ref sessions

As usual, green is user input, white are yoda responses.  

`+f` turns forward references on. The complementary -f turns them off again.  
Not to be confused with instant resolving, though the applied mechanisms are roughly the same:  
forwardrefs relate to an attempt to compile (yet) unknown words, as demonstrated on the line  `: foo bar ;`  
`bar` isn't known at that time, but compiles nevertheless.  
After that, the prompt shows "(1)" between parenthesises. This is an indicator of the count of (yet) unresolved words, caused by the unknown "bar" word.  
Next line defines the word bar, thereby resolving the forward reference. As consequence does the indicator of unresolved words count disappear from the prompt.  
Though `bar` has created a another yet unresolved reference to `hello`, this `hello` can be found in the library, where I keep it for testing purposes. It is immediately resolved from library, no question asked, and no indicator shown.  
Now `foo` calls `bar`, and `bar` calls `hello`, both the result of forward references.  Still, execution of `foo` causes execution of `hello`.

![Session 1](http://snap.scarydevilmonastery.net/github/1642985163914354202d.png)


***


The not-to-be-confused-with instant resolves pertain to resolving unknown words from library which were entered while interpreting, for immediate execution. Here's an example how this looks like:  

![Session 2](http://snap.scarydevilmonastery.net/github/1642986552686547624d.png)

executing `files`  (which was forward referenced and compiled from library that very moment that it was entered too) show the list of files yoda has already compiled from. The last file in that list is "files", because that's where the just executed `files` word came from. There is no `hello` yet.  
Still, hello will be compiled, then executed, when interpreter encounters the `hello` word in input. Next `files` shows that the library file "hello", where the word `hello` came from, was added to the list of files.  
Instant resolves can be turned on and off with +i and -i. They are (currently) enabled by default, while forward references (+f, -f) are turned off by default.  
Trying to execute a word which can't be resolved with instant resolves will, as usual, result in a "word not found" error.  
On the other hand will compiling an unknown word as forward reference *not* result in an error, but in the compiler patiently waiting for the word to eventually become resolvable.
