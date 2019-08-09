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

[uctags]: https://ctags.io/ 'Universal Ctags'
[uctags-docs]: http://docs.ctags.io/en/latest/news.html 'Universal Ctags Docs'
[uctags-repo]: https://github.com/universal-ctags/ctags 'Universal Ctags Repo'
[perl-compiling]: https://vimhelp.org/if_perl.txt.html#perl-compiling 'Compiling Vim with Perl Interface'
[vundle]:  https://github.com/VundleVim/Vundle.vim 'Vundle, the plug-in manager for Vim'
[neobundle]: https://github.com/Shougo/neobundle.vim 'Next generation Vim package manager'
[vimplug]: https://github.com/junegunn/vim-plug 'Minimalist Vim Plugin Manager'
[pathogen]: https://github.com/tpope/vim-pathogen 'pathogen.vim: manage your runtimepath'
[vim-syn-files]: https://vimhelp.org/syntax.txt.html#%3Asyn-files 'Vim Syntax Files'
[bufwritepost]: https://vimhelp.org/autocmd.txt.html#BufWritePost 'BufWritePost'
[readtags]: http://docs.ctags.io/en/latest/news.html#readtags 'Readtags'
[data-munge]: https://metacpan.org/pod/Data::Munge 'Data::Munge - various utility functions'
[list2re]: https://metacpan.org/pod/Data::Munge#list2re-LIST 'list2re LIST'
[cpan]: https://www.cpan.org/ 'Comprehensive Perl Archive Network'
[installing-modules]: https://www.cpan.org/modules/INSTALL.html 'How to install CPAN modules'
[syn-files]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/Syn-Files 'Syn Files'
[executable]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_executable 'g:uctags_executable'
[tags-file]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_tags_file 'g:uctags_tags_file'
[extra-args]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_extra_args 'g:uctags_extra_args'
[use-keyword]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_use_keyword 'g:uctags_use_keyword'
[skip-non-keyword]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_skip_non_keyword 'g:uctags_skip_non_keyword'
[use-only-match]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_use_only_match 'g:uctags_use_only_match'
[use-keyword-over-match]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_use_keyword_over_match 'g:uctags_use_keyword_over_match'
[use-perl]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_use_perl 'g:uctags_use_perl'
[max-syn]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_max_syn 'g:uctags_max_syn'
[skip-kind-for]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_skip_kind_for 'g:uctags_skip_kind_for'
[kind-to-hlg]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_kind_to_hlg 'g:uctags_kind_to_hlg'
[default-match]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_default_match 'g:uctags_default_match'
[match-map]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_match_map 'g:uctags_match_map'
[args]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_args 'g:uctags_args'
[hl-group-map]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_hl_group_map 'g:uctags_hl_group_map'
[lang-map]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_lang_map 'g:uctags_lang_map'
[updatetags]: #updatetags ':UpdateTags'
[createsynfiles]: #createsynfiles ':CreateSynFiles'
[updatesynfile]: #updatesynfile ':UpdateSynFile'
[deleteallsyn]: #deleteallsyn ':DeleteAllSyn'
[src-file]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/Definitions#source-file 'Source File Definition'
[src-syn-file]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/Definitions#source-syn-file 'Source Syn File Definition'
[inc-dir]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/Definitions#include-directive 'Include Directive Definition'
[inc-file]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/Definitions#include-file 'Include File Definition'
[inc-syn-file]: https://github.com/FrancescoMagliocco/vim-uctags/wiki/Definitions#include-syn-file 'Include Syn File Definition'
[vim]: https://www.vim.org/ 'Vim - the ubiquitous text editor'