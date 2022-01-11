yoda provides a few exploration facilitations which can help finding your way through it quickly:  
* see \<word>  
  "decompile" a word, showing the corresponding bash function and generated code
* where \<word>  
   show file name and line where a word was defined   
* review \<word>  
   uses the information of "where" to open file in editor and jump to line.  
   Requires either a supported editor, or adding support for those not yet supported (which is  
   generally easy to do). Editor needs to be able to jump to specified line.
* about \<word>  
   show information about word  
   at this time, for only about half of all words has information been written, with increasing tendency
* doc \<word>
   similar to about, but open about text in the editor
* help  
   a page of static help text
* topics
   overview of descriptions of selected topics.
* \<u> topic
   open one of the topics shown in the output of execution of word "topics" above:  
   specify the number which is written left of the topic name as "u"
