Syn Files are identical to Vim's [Syntax Files][vim-syn-files] except, rather
than be associated for a particular language, they are associated for a single
file.  Furthermore, **Syn Files** are simply a Vim Script of either
*syn-keyword* commands, *syn-match* commands or both<sup>\*</sup>―*syn-match*
being the default.  
<sup>\* The option [g:uctags\_use\_keyword][use-keyword] is the main contributor
in using both *syn-keyword* and *syn-match* commands.</sup>

Syn Files are named by appending *.syn* to a filename.  That being said, you can
easily recognize what source file<sup>\*</sup> a Syn File is associated to: A
Syn File with name *foobar.c.syn* would be associated to the source
file<sup>\*</sup> *foobar.c*.  
<sup>\* *source file* is not to be confused with [source file][src-file] in this
context.  In this context, *source file* refers to any file that can have a Syn
File generated for.</sup>

Syn Files are created with the [:CreateSynFiles][createsynfiles] command.  When
executing `:CreateSynFiles`, a Syn File will be created for every file in the
tags file that is a language homogeneous to the language of the [source
file][src-files] which `:CreateSynFils` was issued from.

#### Example
The source file *foobar.c* is where `:CreateSynFiles` was issued from (*issued*
meaning: That is where the user executed the `:CreateSynFiles` command).  All
files in the tag file with languages homogeneous to the language of `C`, will
have Syn Files generated for them; this includes the language `C++` as there
isn't *much* distinction between the two, and in some cases are interchangeable.
The same goes for when `C++` is the language of the source file where
`:CreateSynFiles` was issued from: all files in the tag file that consist of the
language `C` will have Syn Files generated as well.