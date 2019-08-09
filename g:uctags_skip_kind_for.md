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