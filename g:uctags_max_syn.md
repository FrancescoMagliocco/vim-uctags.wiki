**Default: 0 (Unlimited)**  
Determines the max amount of [Syn Files][syn-files] to be processed and included
when updating the [source Syn File][src-syn-file] with the command
[:UpdateSynFile][updatesynfile].

Setting this to 1 will only process and update the source Syn File.

For projects that have an abundant amount of [include directives][inc-dir] in a
single [source file][src-file], or where stacks of include directives are found
several levels deep; setting a limit for how many can be processed and included
can improve performance substantially.  The downfall however is, some
*objectts*―and I use the term *objects* loosely here―may not be highlighted if
the *object* was defined in a include directive deeper than what
`g:uctags_max_syn` was set to.

#### TODO
- [ ] Make values any less than 0 be unlimited, so 0 can be specified to
determine nothing is to be done when [Updating a Syn File][updatesynfile].