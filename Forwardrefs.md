### Quick run through example forward ref sessions

As usual, green is user input, white are yoda responses.  

`+f` turns forward references on. The complementary -f turns them off again.  
Not to be cofused with instant resolving, though the applied mechanisms are roughly the same:  
forwardrefs relate to an attempt to compile (yet) unknown words, as demonstrated on the line  `: foo bar ;`  
`bar` isn't known at that time, but compiles nevertheless.  
After that, the prompt shows "(1)" between parenthesies. This is an indicator of the count of (yet) unresolved words, caused by the unknown "bar" word.  
Next line defines the word bar, thereby resolving the forward reference. As consequence does the indicator of unresolved words count disappear from the prompt.  
Though `bar` has created a another yet unresolved reference to `hello`, this `hello` can be found in the library, where I keep it for testing purposes. It is immediately resolved from library, no question asked, and no indicator shown.  
Now `foo` calls `bar`, and `bar` calls `hello`, both the result of forward references.  Still, execution of `foo` causes execution of `hello`.

![Session 1](http://snap.scarydevilmonastery.net/github/1642985163914354202d.png)

