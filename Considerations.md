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
