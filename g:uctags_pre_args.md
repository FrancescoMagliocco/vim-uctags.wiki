**Default: See _plugin/uctags/uctags\_globals.vim_**  
These arguments are prepended to [g:uctags\_args][args]; hence, they will
**PREVAIL IS NOT ACCURATE** prevail over `g:uctags_args`.

The purpose for this is when the precedence of arguments is significant,
specifying them here will assure they will appear before `g:uctags_args` and
[g:uctags\_extra\_args][extra-args].

#### Example
Take into consideration that you want to enable all *$kinds* with the exception
of `C` *variables*.  To achieve this, one might be tempted to do the following:

```vim
if !exists('g:uctags_extra_args')
  let g:uctags_extra_args = {}
endif

let g:uctags_extra_args['--kinds-all='] = '*'
let g:uctags_extra_args['--kinds-c=']   = '-{variable}'
```

At first glance, this looks appropriate: `--kinds-c='-{variable}'` has a higher
precedence, but if you recall, dictionaries in Vim guarantee no order; the order
is arbitrary.  With that said, `--kinds-c='-{variable}'` could appear before
`--kinds-all='*'` resulting the latter having precedence; furthermore, producing
undesirable results: *variable* will still be enabled for the language `C` as
`--kinds-all='*'` will override `--kinds-c='-{variable}'`.

To successfully achieve the desired results, we would perform the following:

```vim
if !exists('g:uctags_pre_args')
  let g:uctags_pre_args = {}
endif

let g:uctags_pre_args['--kinds-all='] = '*'

if !exists('g:uctags_extra_args')
  let g:uctags_extra_args = {}
endif

let g:uctags_extra_args['--kinds-c='] = '-{variable}'
```

Now *variable* for the language `C` is guaranteed to be disabled.

#### Issues
Currently, along with [g:uctags\_args][args], `g:uctags_pre_args` does
hold some crucial arguments that Vim-UCTags depends on in order function
accordingly.  Therefore, changing `g:uctags_pre_args` in your *.vimrc* could
prove to be fatal.

#### TODO
- [x] Have critical *args* be defined in a script scope variable
- [ ] Have critical *pre-args* be defined in a script scoped variable
- [x] Have critical *post-args* be defined in a script scoped variable
- [ ] Have a global option to disable critical arguments―could prove useful for
debugging.
