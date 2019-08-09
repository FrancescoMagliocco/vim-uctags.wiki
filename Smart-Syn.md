Prior to highlighting a [source file][src-file] of languages that utilize
[include directives][inc-dir], the tags file is searched for any include
directive that the source file has.  With those found include directives,
Vim-UCTags attempts to locate the corresponding [include file][inc-file] for
each of the include directives.

Each include file found is then added to two different lists:
1. Used for iterating the found include files
2. Used for keeping track of what include files have been found―we will refer to
   this one as the *skip list*―so we don't analyze an [include Syn
   File][inc-syn-file] associated with the include file more than once during
   recursive iterations (Even if there is no include Syn File for an include
   file, we sill keep track so we know to skip it if encountered again)

We iterate the found include files, skipping ones that don't have an include Syn
File.  For include files that do have one, the *syn-pattern* or *syn-keyword*
section in each line of the include Syn File is compared against each line in
the source file, looking for a match.

If a match is found and the [source Syn File][src-syn-file] doesn't contain an
exact replica of the whole line *syn-pattern* or *syn-keyword* was part of; that
whole line will be appended to the source Syn File.

<sup>Though it would be more efficient to check if the source Syn File doesn't
already contain an exact replica of the whole line *syn-pattern* or
*syn-keyword* was part of; we wouldn't be able to remove *syn-pattern* and
*syn-keyword* commands from the source Syn File for *syn-patterns* or
*syn-keywords* that aren't present in the source file.</sup>

After the *syn-pattern* or *syn-keyword* section in each line of the include Syn
File has been compared to each line in the source file, the include file
associated with the include Syn File is then treated in a similar way the source
file was:

> The tags file is searched for any include directives the include file
> contains.  Vim-UCTags attempts to locate the include file for each found
> include directive, ignoring ones that are already in the *skip list*.  All
> newly found include files are added to the two previously mentioned lists and
> each include file that has an include Syn File is compared to the source file,
> performing the same operation as before.

This process continues until there are no more include directives found or if
the limit set in option [g:uctags\_max\_syn][max-syn] is reached―whatever comes
first.