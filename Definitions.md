In order to understand this **README** more effectively, the meaning of a few
distinct terms are to be made ambiguous, but still correlative.  Furthermore,
recognized words will be used sequentially to form lucid phrases.  All
definitions hold applicable throughout any encounters in this text unless
explicitly specified.

### *source file*
The phrase *source file* is used to identify the file in the current active
buffer of Vim: When you press <kbd>i</kbd> and start typing... The buffer that
you're typing in is the *source file*.

### *source Syn File*
The phrase *source Syn File* will be used to identify the [Syn File][syn-files]
associated with the [source file][src-file].  The *source Syn File* may not
always exists when being referred to.

### *include directive*
When referring to the term *include directive*, it will be ambiguous such that,
*import delcarations* i.e. `C#` `namespace`, `Python` `import` and anything
alike; are validly represented.

### *include file*
The phrase *include file* will refer to the file regarded in an [include
directive][inc-dir].

```c
// include directive
#include "include-file.h"
```

### *include Syn File*
The phrase *include Syn File* will be used to identify the [Syn File][syn-files]
associated with the [include file][inc-file].  The *include Syn File* may not
always exists when being referred to.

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