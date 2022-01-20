
* I can't perform a real warm start, with reinitialised bash call stack. The only way I can think of will also empty the dictionary - that's a rather harsh thing to happen in response to, say, a typo.
   therefore will errors and breaks (Ctrl-C) pile up new `quit` instances on top of those which got interrupted or error trapped.

* Can't pipe input to yoda  
   yoda <<< "words"  
   echo "words" | yoda  

Those will fail. while "words" will be initially executed,
input doesn't catch the condition that it run out of it,
and repeats querying.  
It should "bye" instead.

   yoda "words" will be accepted, and exit to calling shell after execution.

