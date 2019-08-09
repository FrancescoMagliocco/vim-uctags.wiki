Vim-UCTags is full of features!  Vim-UCTags also changes how it functions on
occasion―sometimes frequently.  I am regularly profile functions and comparing
different approaches to achieve the same results but more efficiently.

Missing highlighting for some languages have been added:
- javascript
- c
- c#

**THIS MAY NOT HAVE TO BE INCLUDED**  
Max depth an include Syn File can be processed

Critical Args are always passed with soon an option being implemented to disable
them.

Universal-Ctags doesn't recognize `using foo.bar;` as an *import*; a custom
regex pattern has been added to bypass this.  There is no option to turn it off.

**STILL NEEDS WORK**  
Some features still need to be implemented and some are just a thought.  The
list of features you're about to see is not the full list, and there will be for
sure some features left out or forgotten.

[Syn Files](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Syn-Files)  
[Smart Syn](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Smart-Syn)  
[Smart Syntax Files](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Smart-Syntax-Files)

### Recognizes Header Guards
This feature has just recently been implemented.  When working with the
languages `C` and `C++`, after searching the tags for
[include directives][inc-dir]; if multiple [include files][inc-file] are found
for an include directive, the way the correct include file is selected is by
taking the directory of the file the include directive was found in and prefix
it to the file name the multiple include files were found under.  We replace any
forward slashes (*/*) and periods (*.*) with underscores (*\_*) and make the
whole string uppercase.  We use this to correlate a macro tag (Tags of $kind
*"macro"*) in the tags file and cross reference the *$input* section of the
macro tag to the *$input* section of each tag of the include files found for the
include directive, selecting the include file where the *$inputs* cross
referenced are indistinguishable.

## Future Features
- [ ] Option to specify additional *external* [Syn][syn-files] and tag files
- [ ] Have Vim-UCTags read a `config` file if present in the project root directory