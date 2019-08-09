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