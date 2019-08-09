**Default: 0**  
When enabled, Vim will use *syn-keyword* (If
[g:uctags\_use\_only\_match][use-only-match] is disabled) and *syn-match* (If
[g:uctags\_skip\_non\_keyword][skip-non-keyword] is disabled) when highlighting.

**SAYING HIGHLIGHTING IS INCORRECT...partially**

It is not recommended to use *syn-keyword* for highlighting.  Even though
*syn-keyword* is a lot faster than *syn-match*, it is also a lot less accurate
than *syn-match* and you will run into issues with tags that have the same
*$name* but are of different *$kinds*.

#### TODO
- [ ] Explain in more detail
- [ ] Give example