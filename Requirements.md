Vim-UCTags has one mandatory requirement: [Universal-Ctags][uctags], which can
be built from source at [GitHub][uctags-repo], or installed using your package
manager.

### apt-get
For Debian and Debian derivatives, you can run the following in a terminal of
your choosing:

```bash
sudo apt-get -fV install universal-ctags --no-install-recommends
```

### pacman
For Arch Linux and Arch Linux derivatives, you can run the following in a
terminal of your choosing:

```bash
pacman -Syu universal-ctags-git
```
<sup>**NOTE:** You may need to issue this through `sudo` if you do not have
sufficient privileges.</sup>

Additionally, you will need the `find` command―provided by the
*findutils*<sup>\*</sup> (Should be installed by default if on
Linux)<sup>\*\*</sup> package.  
<sup>\* Package name based on Debian repositories.</sup>  
<sup>\*\* If not installed by default, consult your package manager.</sup>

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
[syn-files]: #syn-files 'Syn Files'
[executable]: #guctags_executable 'g:uctags_executable'
[tags-file]: #guctags_tags_file 'g:uctags_tags_file'
[extra-args]: #guctags_extra_args 'g:uctags_extra_args'
[use-keyword]: #guctags_use_keyword 'g:uctags_use_keyword'
[skip-non-keyword]: #guctags_skip_non_keyword 'g:uctags_skip_non_keyword'
[use-only-match]: #guctags_use_only_match 'g:uctags_use_only_match'
[use-keyword-over-match]: #guctags_use_keyword_over_match 'g:uctags_use_keyword_over_match'
[use-perl]: #guctags_use_perl 'g:uctags_use_perl'
[max-syn]: #guctags_max_syn 'g:uctags_max_syn'
[skip-kind-for]: #guctags_skip_kind_for 'g:uctags_skip_kind_for'
[kind-to-hlg]: #guctags_kind_to_hlg 'g:uctags_kind_to_hlg'
[default-match]: #guctags_default_match 'g:uctags_default_match'
[match-map]: #guctags_match_map 'g:uctags_match_map'
[args]: #guctags_args 'g:uctags_args'
[hl-group-map]: #guctags_hl_group_map 'g:uctags_hl_group_map'
[lang-map]: #guctags_lang_map 'g:uctags_lang_map'
[updatetags]: #updatetags ':UpdateTags'
[createsynfiles]: #createsynfiles ':CreateSynFiles'
[updatesynfile]: #updatesynfile ':UpdateSynFile'
[deleteallsyn]: #deleteallsyn ':DeleteAllSyn'
[src-file]: #source-file 'Source File Definition'
[src-syn-file]: #source-syn-file 'Source Syn File Definition'
[inc-dir]: #include-directive 'Include Directive Definition'
[inc-file]: #include-file 'Include File Definition'
[inc-syn-file]: #include-syn-file 'Include Syn File Definition'
[vim]: https://www.vim.org/ 'Vim - the ubiquitous text editor'
