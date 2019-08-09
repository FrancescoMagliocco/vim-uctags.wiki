**Default: 'ctags-universal'**  
Name of the Universal-Ctags executable.  Typically the default should suffice.

If you built Universal-Ctags manually and you didn't change `--program-prefix`
or `--program-transform-name`, set `g:uctags_executable` to *'ctags'* (Shown
below)

#### NOTE
If you did change `--program-prefix`, make sure to append *ctags* to
`g:uctags_executable`

##### Examples:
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

#### TODO
- [ ] Make the examples more appealing