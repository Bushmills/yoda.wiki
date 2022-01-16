Items I'm not sure whether adding or implementing those would be of advantage.

* #### save-system
    I tend towards building from source, possibly from a load- and
    configure-file, rather than saving a snapshot which may be harder
    to recreate, and am therefore inclined to skip such a feature.

* #### move `quit` from postlib to yoda, launch as already defined word rather than compiling from postlib when needed
    that has already happened.

* #### move help text to separate file.
    Parse text, allowing some sort of hyperlinking -> integrated
    documentation wiki, which could at the same time serve as a
    demonstration for yoda code.

* #### rename yoda to 0x18afde
    this would make it unnecessary to come up with some weird wording for
    what the acronym "yoda" stands for - yoda would then merely be the
    numeric radix 36 representation of the name 0x18afde and mostly used
    because of matter of convenience.

* #### remove topics documentation items and link to github wiki instead.
    or wget/curl them from yoda files directory if not locally installed,
    for a choice of offline/online texts

* #### remote documentation 
    I'm currently experimenting with documentation remotely accessed and
    read from github on request, as online documentation. While raw text
    documentation files need a web transfer utility like GET or curl, wiki
    style markdown pages rely on presence of pandoc for conversion to plain
    text. Given that the advantage of markdown are rather limited when
    converting to plain text anyway, the overhead for pandoc may not justify
    the limited benefits, and I tend towards the lower threshold plain text
    solution with curl or GET.
    With curl available, executing "topic1" should give a test output of
    one remotely stored topic.

* #### resolving forward references from library
    I've been undecided where the golden middle can be found for forward
    references resolved through postlib. The choice needed to be taken
    comes from this situtation:  
    * there is no dependency file, which lets compiler know which lib
      contains which words  
    Consequence is that when it's looked for source if a a forward
    referenced word, postlib either needs to be very long (containing
    many potential forward references) or overly detailed (telling through
    conditional compilation what lib to load in response to what words
    are unresolved). Also, the resolving granularity of included source
    files tends to be not very high, as well as sometimes protected from
    reloading.
    I'm thinking of trying out this scheme:  
    * each word goes into its own file (or small number of closely related
    words)
    * each file carries in its first line the names of those words it
      could resolve
    * files may be split out over sub directories  

    This would
    * provide high granularity (that is, compiles only what's actually needed)
    * result in a very short postlib
    * offer a simple way of "dependency file" generation to locate the files
    containing the definitions of the word(s) the compiler is interested
    in.
    * prevents needing to parse lines and lines of non-included code until
    the lines supplying the needed code are encountered.

    Most of the above has already been implemented and needs some
    more rigorous testing and removal of duplicate code resp. better
    factoring. Some libraries have been converted to a more or less
    one-word-one-file format, which does away with the need of a lot of
    conditional compilation (or rather, skipping unwanted code). Also,
    postlib is now completely empty because of it, and could possibly
    be removed now.
    