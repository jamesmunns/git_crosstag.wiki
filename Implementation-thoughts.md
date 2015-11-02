Come up with some kind of unique tag prefix, maybe something like `#+` that can live inside of comments (if `#` isn't already a comment in that language).

Come up with some kind of tag syntax/grammar, like:
* `#+path/to/file.py:get_function()` for a function
* `#+path/to/another.cpp:Classname` for a class
* `#+path/from/some/file.c:MyFooType_t` for a typedef
* `#+<subrepo>/to/newfile.py:1234` for a reference to another repo and line number

Once a list of all tags in a commit is prepared, use some kind of parser/lexer to gain context info for the files tagged if context awareness is necessary. Maybe borrow from Pygment's system?

Provide a tool that checks whether all references are valid. This can then be extended to catch if references have just been broken, then maybe auto-fix them for things like renames, file movements?
