As CTalk is compiled to C, it is possible to reference definitions in C. It is, however, impossible to reference CTalk
definitions from C.

Instead of `#include file` in C, referencing a C header (or source file even) is done with `extern file`. Use `<>` or
`""` accordingly (same in C).

As CTalk mangles its definitions (including unique ones), proper wrapper definitions have to be performed before
referencing.

Consider the following:

```
// In file bounds.h

#include <stdio.h>
#include <stddef.h>

#define UPPER_BOUND 10
#define LOWER_BOUND 0

struct Boundary
{
  size_t upper;
  size_t lower;
};

extern void count_boundary (struct Boundary bounds);
```

```
// In file bounds.c

#include "bounds.h"

void count_boundary (struct Boundary bounds)
{
  size_t i;
  for (i = bounds.lower; i < bounds.upper; ++i)
  {
    printf("%d\n", i);
  }
}
```

To access (and export) everything in `bounds.h`, the `bounds.ct` would look like this:

```
extern "bounds.h";

module bounds
    export extern macro UPPER_BOUND "UPPER_BOUND";
    export extern macro LOWER_BOUND "LOWER_BOUND";

    export extern typename Boundary "struct Boundary";

    export extern function count_boundary bounds: _::Boundary "count_boundary";
end;
```

`extern macro` is the way to map external variables and constants. It can also be mapped to function macros. They are
similar to function definitions except there are no type signatures present on parameters and the function itself.