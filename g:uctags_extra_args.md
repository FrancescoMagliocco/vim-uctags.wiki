**Default: {}**  
Extra arguments to pass to Universal-Ctags.

Extra arguments are specified using a dictionary.  The format to specify extra
arguments is:  

    {option}[=]:{value}

The equal sign is only needed if the option requires a value.  `{value}` is
always needed even if the option doesn't require a value; in such case, just
give an empty string (*''*) for `{value}`:

```vim
if !exists('g:uctags_extra_args')
  let g:uctags_extra_args = {}
endif

let g:uctags_extra_args['-R'] = ''
```

Everything specified in `g:uctags_extra_args`, has a higher precedence than the
arguments provided internally by [g:uctags\_args][args].  As a
consequence, if `g:uctags_extra_args` and `g:uctags_args` have identical keys,
the value in `g:uctags_extra_args` will replace the value in `g:uctags_args` for
the identical key.

All keys in `g:uctags_extra_args` that are unique, will be appended to
`g:uctags_args`.

```vim
if !exists('g:uctags_args')
  let g:uctags_args = {}
endif

if !exists('g:uctags_extra_args')
  let g:uctags_extra_args = {}
endif

let g:uctags_args['-R']           = ''
let g:uctags_args['--kinds='] = '*'
let g:uctags_args['--kinds-c=']   = '+{header}'

let g:uctags_extra_args['--recurse']  = ''
let g:uctags_extra_args['--kind=']    = ''
let g:uctags_extra_args['--kind-C='] = '-{header}'

```

Every key here is unique, even though the options in keys for `g:uctags_args`
have the exact same meaning as the options in keys for `g:uctags_extra_args`;
however, the results are different as their `{values}` are different.

For keys `-R` and `--recurse`, the results of both are equivalent; however, the
remaining keys is where we run into confliction:
- The keys `--kinds` and `--kind` in `g:uctags_args` and `g:uctags_extra_args`
  respectively, are unique as the former has a *s* appended, whereas the latter
  does not.  Furthermore, the value for each of these keys have different
  results, and which one to prove significant is inconclusive.
- The keys `--kinds-c` and `--kind-C` in `g:uctags_args` and
  `g:uctags_extra_args` respectively, are unique for the same reason as
  mentioned in the previous point: the former has a *s* appended, whereas the
  latter does not.  Moreover, similar to the previous point, the value for each
  of these keys have different results, and which one to prove significant is
  inconclusive.
  
  You may have noticed the *c* in the former is lowercase, whereas in the latter
  it is uppercase.  This is neglected as each key in `g:uctags_args` and
  `g:uctags_extra_args` are converted to lowercase.

If you want to change the value of a default argument, do so here, not by
changing `g:uctags_args`.  You are likely to break Vim-UCTags if change
`g:uctags_args`

Vim-UCTags will not be able to understand the tags file if the option `--fields`
contains the `-K` flag.  Consequently, the `--fields` option requires the `+K`
flag to function correctly.  From the current development state, the *$kind* of
tag must be described as a *full-name* and not a *single-letter*.  In the
future, this is likely to change.

In order for Vim-UCTags to parse the tag file, Vim-UCTags requires the option
`--fields` to contain the `+z` (or `+{kind}`) and `+l` (or `+{language}`) flags.

#### WARNING
If both `g:uctags_args` and `g:uctags_extra_args` hold the same option―key―,
whatever was stored in the former for that option, will be discarded and
replaced with what `g:uctags_extra_args` held for that option.  This includes
critical arguments that make Vim-UCTags function correctly.  There **will** be a
fix for this.

#### TODO
- [x] Create option `g:uctags_pre_args`
- [ ] Create option `g:uctags_post_args`
- [x] When parsing args, convert to lowercase
- [ ] When parsing args, recognize similar options: `-R` and `--recurse` are the
same.  `--kinds` and `--kind` are the same.  Doing this will have the added
ability to warn on invalid arguments