**Default: 'ctags-universal'**  
Name of the universal-ctags executable.  Typically the default should suffice.
If you built universal-ctags manually and didn't change `--program-prefix` or
`program-transform-name`, set `g:uctags_execuable` to *'ctags'* (Shown below)
in your *.vimrc*.
```vim
let g:uctags_executable = 'ctags'
```

#### NOTE
If you did change `--program-prefix`, make sure to append *ctags* to
`g:uctags_execuable`:

##### Examples
If you're confused as to if you need to include a dash (*-*) when setting
`g:uctags_executable`, the following should give you some clarification.
`--program-prefix=my`
```vim
let g:uctags_executable = 'myctags'
```
`--program-prefix=my-`
```vim
let g:uctags_executable = 'my-ctags'
```
`--program-prefix=my-ctags`
```vim
let g:uctags_executable = 'my-ctagsctags'
```

##### TODO
- [ ] Make the example more appealing
