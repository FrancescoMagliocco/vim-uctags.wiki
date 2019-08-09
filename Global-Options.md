This section will break down each global option, explaining what the option
does, if the option depends on another option or options, whether or not those
options need to be set and what the outcome will be with different combinations
of options.  The default value of options will also be shown where applicable.
The default of some options will require you to refer to the source code.

[g:uctags_executable](https://github.com/FrancescoMagliocco/vim-uctags/wiki/guctags-executable)  
**Default: 'ctags-universal'**  

#### TODO
- [ ] Make the examples more appealing

[g:uctags\_tags\_file](https://github.com/FrancescoMagliocco/vim-uctags/wiki/guctags-tags-file)  
**Default: 'tags'**  

[g:uctags\_pre\_args](https://github.com/FrancescoMagliocco/vim-uctags/wiki/guctags-pre-args)  
**Default: See _plugin/uctags/uctags\_globals.vim_**  

#### TODO
- [x] Have critical *args* be defined in a script scope variable
- [ ] Have critical *pre-args* be defined in a script scoped variable
- [x] Have critical *post-args* be defined in a script scoped variable
- [ ] Have a global option to disable critical arguments―could prove useful for
debugging.

[g:uctags\_extra\_args](https://github.com/FrancescoMagliocco/vim-uctags/wiki/guctags-extra-args)  
**Default: {}**  

#### TODO
- [x] Create option `g:uctags_pre_args`
- [ ] Create option `g:uctags_post_args`
- [x] When parsing args, convert to lowercase
- [ ] When parsing args, recognize similar options: `-R` and `--recurse` are the
same.  `--kinds` and `--kind` are the same.  Doing this will have the added
ability to warn on invalid arguments

[g:uctags\_use\_keyword](https://github.com/FrancescoMagliocco/vim-uctags/wiki/guctags-use-keyword)  
**Default: 0**  

#### TODO
- [ ] Explain in more detail
- [ ] Give example

[g:uctags\_skip\_non\_keyword](https://github.com/FrancescoMagliocco/vim-uctags/wiki/guctags-skip-non-keyword)  
**Default: 0**  

[g:uctags\_use\_only\_match](https://github.com/FrancescoMagliocco/vim-uctags/wiki/guctags-use-only-match)  
**Default: 1**  

[g:uctags\_use\_keyword\_over\_match](https://github.com/FrancescoMagliocco/vim-uctags/wiki/guctags-use-keyword-over-match)  
**Default: 0**  

[g:uctags\_use\_perl](https://github.com/FrancescoMagliocco/vim-uctags/wiki/guctags-use-perl)  
**Default: 1 (If Vim is compiled with the `+perl` feature)**  

[g:uctags\_use\_readtags](https://github.com/FrancescoMagliocco/vim-uctags/wiki/guctags-use-readtags)  
**Default: 1**  

[g:uctags\_max\_syn](https://github.com/FrancescoMagliocco/vim-uctags/wiki/guctags-max-syn)  
**Default: 0 (Unlimited)**  

#### TODO
- [ ] Make values any less than 0 be unlimited, so 0 can be specified to
determine nothing is to be done when [Updating a Syn File][updatesynfile].

[g:uctags\_skip\_kind\_for](https://github.com/FrancescoMagliocco/vim-uctags/wiki/guctags-skip-kind-for)  
**Default: See _plugin/uctags/uctags\_globals.vim_**  


[g:uctags\_kind\_to\_hlg](https://github.com/FrancescoMagliocco/vim-uctags/wiki/guctags-kind-to-hlg)  
**Default: See _plugin/uctags/uctags\_globals.vim_**  

#### TODO
- [ ] Finish document
- [ ] Give examples

[g:uctags\_default\_match](https://github.com/FrancescoMagliocco/vim-uctags/wiki/guctags-default-match)  
**Default: { 'start' : '/\\<', 'end' : '\\>/' }**  

#### TODO
- [ ] Finish document

[g:uctags\_match\_map](https://github.com/FrancescoMagliocco/vim-uctags/wiki/guctags-match-map)  
**Default: See _plugins/uctags/uctags\_globals.vim_**  

[g:uctags\_args](https://github.com/FrancescoMagliocco/vim-uctags/wiki/guctags-args)  
**Default: See _plugin/uctags/uctags\_globals.vim_**  


[g:uctags\_hl\_group\_map](https://github.com/FrancescoMagliocco/vim-uctags/wiki/guctags-hl-group-map)  
**Default: See _plugin/uctags/uctags\_globals.vim_**  

#### TODO
- [ ] Finish document
- [ ] Give examples

[g:uctags\_lang\_map](https://github.com/FrancescoMagliocco/vim-uctags/wiki/guctags-lang-map)  
**Default: See _plugin/uctags/uctags\_globals.vim_**  

#### TODO
- [ ] Finish document
- [ ] Give examples