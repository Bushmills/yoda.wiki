Items I'm not sure whether adding or implementing those would be of advantage.

* #### save-system
    I tend towards building from source, possibly from a load- and
    configure-file, rather than saving a snapshot which may be harder
    to recreate, and am therefore inclined to skip such a feature.

* #### rename yoda to 0x18afde
    this would make it unnecessary to come up with some weird wording for
    what the acronym "yoda" stands for - yoda would then merely be the
    numeric radix 36 representation of the name 0x18afde and mostly used
    because of matter of convenience.

* #### tick invokes satisfy when word not present
    allows ticking not yet resolved and compiled words: when tick doesn't
    find a word, it attempts to compile it through the satisfy mechanism,
    then produces the now existing xt. word not found will still be
    produced if satisfy can't resolve the word.
    Counter indication:  tick is sometimes used to interactively check
    presence of a specific word. It may be unwanted to include and
    compile the word as consequence of such a test.

* #### wondering whether zshell may be preferable for using git
    as bash appears to be capable of correcting minor errors in directory
    names only.  I've been typing "gut push" and now also for a change
    "gut pull" so many times, and while it is comforting to know that
    bash doesn't know how to pull guts, the mere thought of pulled guts
    makes me feel uneasy.

* #### memory
    Thinking of examining what ways and methods exist to allocate memory and
    access it by displacment/offset, by pointing a variable to base address of
    allocated RAM, as alternative to virtualising memory through a bash array.

* #### thinking of temporary headers
    done. could call them "local" instead, but "local" may cause confusion
    with local vars.  transient headers are local to the file they've been
    created in.

    akin to "compiled", "interpreted", "headerless", "inline":  "transient"
    "from" would initialise a (nestable) list for those.
    when (nestable) loading of file completes, those headers are trashed.
    Meant to clean out all those factoring words in libraries with little
    potential for reuse.  After all, as they can be set as inlineable, there's
    no penalty in even massive factoring - except a potential wealth of defined
    but unused headers.
    As far I was occasionally using trash or trash$ where applicable, but think
    that a semi-automatic cleanup may be preferable.
