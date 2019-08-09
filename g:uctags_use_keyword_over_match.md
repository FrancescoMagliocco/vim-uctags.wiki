**Default: 0**  
This applies to when a pattern in [g:uctags\_match\_map][match-map] is equal to
[g:uctags\_default\_match][default-match], or if there isn't an entry for the
pattern corresponding to *$kind*―which in that case, `g:uctags_default_match` is
used, resulting in the former condition binding.

It is not recommended to use *syn-keyword* for highlighting.  Even though
*syn-keyword* is a lot faster than *syn-match*, it is also a lot less accurate
than *syn-match* and you will run into issues with tags that have the same
*$name* but are of different *$kinds*.