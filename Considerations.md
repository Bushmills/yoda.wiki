Items I'm not sure whether adding or implementing those would be of advantage.

* #### save-system
    I tend towards building from source, possibly from a load- and configure-file, rather than saving a snapshot
    which may be harder to recreate, and am therefore inclined to skip such a feature.

* #### move interpreter into primitives and launch from there, rather than compiling from postlib when needed
    seriously considering this, launching quit when no command line was specified.  
    That's happening already now, though quit is still forward referenced and compiled from library, which should
    render yoda unwilling to start without command line parameters if library isn't present. Given that quit is a
    mere few lines, I'll probably move it.

* #### move help text to separate file.
    Parse text, allowing some sort of hyperlinking -> integrated documentation wiki, which could at the same time
    serve as a demonstration for yoda code.

* #### rename yoda to 0x18afde
    this would make it unnecessary to come up with some weird wording for what the acronym "yoda" stands for -
    yoda would then merely be the numeric radix 36 representation of the name 0x18afde and mostly used because
    of matter of convenience.

* #### remove topics documentation items and link to github wiki instead.
    or wget/curl them from yoda files directory if not locally installed, for a choice of offline/online texts
