Items I'm not sure whether adding or implementing those would be of advantage.

* #### save-system
    I tend towards building from source, possibly from a load- and configure-file, rather than saving a snapshot which may be harder to recreate, and am therefore inclined to skip such a feature.

* #### move interpreter into primitives and launch from there, rather than compiling from postlib when needed
    seriously considering this.

* #### considering to merge yoda and primitives.sh into a single file  
    this step would undo the need for yoda to know its own location only to find its primitives, making code to deal
    with the case of primitives not found superfluous, and solves the quirk that `review` opens primitives.sh in
    order to display constants and variables defined in yoda

* #### move help text to separate file.
    Parse text, allowing some sort of hyperlinking -> integrated documentation wiki

* #### rename yoda to 0x18afde
    this would make it unnecessary to come up with some weird wording for what the acronym "yoda" stands for -
    yoda would then merely be the numeric radix 36 representation of the name 0x18afde and mostly used because
    of matter of convenience.

* #### remove tib
    only few places where it's used internally, not even exposing it in yoda.  
    I might settle for using top of string stack consequently (which is already
    done with exposed evaluate$) - still hesitating because need to explore effects
    on modifying string stack items from evaluated string, but I think there shouldn't
    be any, as evaluated line is transferred to environment variable before evaluation.  
    Error handler needs attention - highlighting error word on printed input line still
    requires access to input line as it was before processing started. Maybe, remove
    "evaluate" which operates from tib, use evaluate$ and keep original line in tib for
    error - not much gained but an eliminated "evaluate" word which could then be redefined
    to work on address, count instead.
