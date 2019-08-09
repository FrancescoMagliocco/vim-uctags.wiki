**Default: 1**  
When enabled, Vim will **only** use the much slower, but much **much** more
accurate *syn-match*.

`g:uctags_use_only_match` has a higher precedence than:
- [g:uctags\_use\_keyword][use-keyword]
- [g:uctags\_skip\_non\_keyword][skip-non-keyword]
- [g:uctags\_use\_keyword\_over\_match][use-keyword-over-match]

Regardless the state of the mentioned options; `g:uctags_use_only_match` will
not be affected when enabled.