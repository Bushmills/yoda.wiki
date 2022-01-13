yoda provides a few exploration facilitations which can help finding your way through it quickly:  
* `see`  
   "decompile" a word, showing the corresponding bash function and generated code.  
   Example: `see quit`
* `where`  
   show file name and line where a word was defined  
   Example: `where quit`
* `review`  
   uses the information of `where` to open file in editor and jump to line.  
   Requires either a supported editor, or adding support for those not yet supported (which is  
   generally easy to do). Editor needs to be able to jump to specified line.  
   Example: `review quit`  
   The currently supported editors are [these](https://github.com/Bushmills/yoda/blob/main/lib/fix), and also
   how support for those was added.
* `about`  
   show information about word  
   at this time, for only about half of all words has information been written, with tendency increasing.  
   Example: `about quit`
* `doc`  
   similar to `about`, but open about text in the editor.  
   Example: `doc quit`
* `help`  
   a page of static help text
* `topics`  
   overview of descriptions of selected topics.  
   I might remove those and instead link to github pages
* `topic`  
   open one of the topics shown in the output of execution of word `topics` above:  
   specify the number which is written left of the topic name as "u".  
   Not all topics have been filled with informative text at this time.  
   Example: `1 topic`  
   I might remove those and instead link to github pages  
* `crossref`  
   produces a list of bash function names, along with their corresponding yoda word names.
   Usually you wouldn't be interested in the bash function names that much, but there are
   situations where the desire to know the function -> word name mapping may arise.  
   For translating a single function name to word name, strip the function name of everything
   except the number, push it to stack and execute `.name`. Example: `1264 .name`  
   To convert a single word name to its function name, tick it and prepend the function name prefix,
   which is by default "yoda_". Example:   `' words .`  ( may give 1264, in which case function name
   is yoda_1264. Actual number may be different, though)
   
   
