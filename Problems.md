
* 2/ yield a floored result, while 2 / are truncated. I'm considering to floor */mod, from which /, */, /mod are all derived.

* < > u< u> are hopefully not broken any longer, but need more rigorous testing, especially with smaller cell sizes such as 16 bit. Some exploration into speeding them up may be due too.

* I can't perform a real warm start, with reinitialised bash call stack. The only way I can think of will also empty the dictionary - that's a rather harsh thing to happen in response to, say, a typo.  
   therefore will errors and breaks (Ctrl-C) pile up new `quit` instances on top of those which got interrupted or error trapped.
