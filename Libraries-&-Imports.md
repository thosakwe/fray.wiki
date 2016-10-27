By default, Fray has no functionality whatsoever, outside of arithmetic, control flow and expression resolution. To add functionality, it is necessary to import *libraries*. Every Fray file is considered a *library*, and exports an infinite number of symbols to be consumed by end-users.

Using the `import` keyword, we can import libraries into our code. The `<core>` library is automatically imported.

There can only be one instance of a library loaded into memory at a time. If a library has already been imported, then importing it will always return the already-present instance.

```
import <func>
import <regex>

main() =>
  src('I got 99 problems, but a **expletive** ain't one.')
    .morph(rgx('[0-9]'))
    .morph(match => match[0])
    .morph(n => '%n girl problems? I feel bad for you, son.')
    .print()
```

You can also import specific members of a library only.

```

import [morph] of <func>

main() => print(morph((n) => n * 2)(3))
```

Libraries can also be imported as namespaces.

```
import <func> as F

main() =>
  F.src(2)
    .morph(n => n * 2)
    .print()
```