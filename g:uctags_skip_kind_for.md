**Default: See _plugin/uctags/uctags\_globals.vim_**  
Specifies *$kinds* of tags for particular (Or all) languages be skipped and not
have *syn-match* and/or *syn-keywords* created for, when [Syn Files][syn-files]
are being created (Or updated) as a result from executing the
[:CreateSynFiles][createsynfiles] command.  This is done so using a dictionary.
The format is:

    {kind}: [{languages|all}]

The key `{kind}` is a string of the *$kind* of tag you wish to disable creating
*syn-match* and *syn-keyword* commands for, for the list of *languages*
specified in value `[{languages|all}]`.

The order for which the list of items appears in the value for key `{kind}` is
insignificant.  If the list of items contains the item *all*, no matter the
position, *all* languages for the *$kind* key `{kind}` the item *all* was part
of, will not have *syn-match* and *syn-keyword* commands created for:

```vim
if !exists('g:uctags_skip_kind_for')
  let g:uctags_skip_kind_for = {}
endif

let g:uctags_skip_kind_for['local'] = ['c', 'c++', 'all']
```

For the example above, not only will languages `C` and `C++` have *syn-match*
and *syn-keywords* commands for the *local* *$kind* of tag skipped and not
created, but no *syn-match* and *syn-keyword* commands will be created for any
*local* *$kind* of tag.

To see a full list of *$kinds*, run the following command in a terminal of your
choosing:

```bash
universal-ctags --list-kinds-full
```

If you want to see a list of language specific *$kinds*, run the following in a
terminal of your choosing:

```bash
universal-ctags --list-kinds-<language>
```

To see a list of languages supported by Universal-Ctags, run the following
command in a terminal of your choosing:

```bash
ctags-universal --list-languages
```

<sup>**NOTE:** `&ft` will not always be a valid language supported by
Universal-Ctags.  For the language `C#`, `&ft` expands to `cs`, and in all cases
except **maybe** when using `readtags`, `cs` will not be valid.  `c#` however
will work no matter the case.  Languages are not case sensitive.  They are all
converted to lowercase internally in Vim-UCTags.</sup>
