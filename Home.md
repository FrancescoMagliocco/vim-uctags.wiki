Vim-UCTags is a Vim Plugin that uses Universal-CTags to highlight syntax of a wide range of languages.  The languages that are supported are that of what is supported by Universal-CTags itself.

This wiki is still being worked on.

For now, most parts of this wiki will just be copied from the **README**, but should make it easier to navigate.

A lot of the links and reference in this wiki wont work.  In time I will have them all fixed.

- [Home](https://github.com/FrancescoMagliocco/vim-uctags/wiki)
- [Requirements](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Requirements)
  - [apt-get](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Requirements#apt-get)
  - [pacman](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Requirements#pacman)
- [Optional Dependencies](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Optional-Dependencies)
  - [Perl](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Optional-Dependencies#perl)
  - [Perl Prerequisites](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Optional-Dependencies#perl-prerequisites)
    - [apt-get](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Optional-Dependencies#apt-get)
    - [pacman](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Optional-Dependencies#pacman)
- [Installing](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Installing)
  - [Vundle](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Installing#vundle)
  - [NeoBundle](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Installing#neobundle)
  - [VimPlug](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Installing#vimplug)
  - [Pathogen](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Installing#pathogen)
- [Definitions](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Definitions)
  - [source file](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Definitions#source-file)
  - [source Syn File](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Definitions#source-syn-file)
  - [include directive](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Definitions#include-directive)
  - [include file](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Definitions#include-file)
  - [include Syn File](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Definitions#include-syn-file)
- [Global Options](https://github.com/FrancescoMagliocco/vim-uctags/wiki/Global-Options)
  - [g:uctags\_executable](https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_executable)
  - [g:uctags\_tags\_file](https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_tags_file)
  - [g:uctags\_pre\_args](https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_pre_args)
  - [g:uctags\_extra\_args](https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_extra_args)
  - [g:uctags\_use\_keyword](https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_use_keyword)
  - [g:uctags\_skip\_non\_keyword](https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_skip_non_keyword)
  - [g:uctags\_use\_only\_match](https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_use_only_match)
  - [g:uctags\_use\_keyword\_over\_match](https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_use_keyword_over_match)
  - [g:uctags\_use\_perl](https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_use_perl)
  - [g:uctags\_use\_readtags](https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_use_readtags)
  - [g:uctags\_max\_syn](https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_max_syn)
  - [g:uctags\_skip\_kind\_for](https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_skip_kind_for)
  - [g:uctags\_kind\_to\_hlg](https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_kind_to_hlg)
  - [g:uctags\_match\_map](https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_match_map)
  - [g:uctags\_args](https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_args)
  - [g:uctags\_hl\_group\_map](https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_hl_group_map)
  - [g:uctags\_lang\_map](https://github.com/FrancescoMagliocco/vim-uctags/wiki/g:uctags_lang_map)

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