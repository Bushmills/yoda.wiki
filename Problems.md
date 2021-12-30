* does> is likely to become messy: I can't have dangling code to jump to, therefore will the does> part need its own function, which can't be created while does> itself is compiled into a not yet finished definition. So does> may possible need to act
like semicolon first, closing the create part, then start compilation to a new definition with synthetic header, associated with the create part.  
Another thought is to use the detokeniser, which, when encountering does>, adds code to the begin of the create part, allowing reaching the does> part by a conditional in the same function.  
Yet another possibility is to store code following does> into an array associated with the defining word, and inline (copy) it into the created words. This actually seems the least effort method to try. Experience shows that does> parts of defining words don't tend to be pages long, therefore the forced inlining should be bearable.
This approach would ask for rerouting detokeniser/optimiser output which is a simple enough thing to do.

* 2/ behaves like its unsigned counterparts. They still lack knowledge that a number with msb set is to be treated as negative number.  * / mod */ /mod */mod should be ok now.  

* < > u< u> are broken, not able to deal with msb.  It's currently only safe to use them in the interval 0...maxint  
