All definitions in CTalk (including unique ones) are mangled. Visibility of definition does not produce a different
mangling scheme.

# Labels

Mangling scheme: `_T<name>`

# Types

Primitives are not mangled.

Mangling scheme (for non-primitives): `_C(<nsFragment's length><nsFragment>)*<name's length><name>`

For example:

```
module ext::coord
    struct Vector3f
        # => _C3ext5coord8Vector3f
    end;
end;
```

# Function and Macros

Mangling scheme:

```
_C(<nsFragment's length><nsFragment>)*<name's length><name>_v
_C(<nsFragment's length><nsFragment>)*<name's length><name>(_<paramName's length><paramName>)+
```

For example:

```
module hello
    export function copy src: [int], dest: [int]
        # => _C5hello4copy_3src_4dest
    end;
    export function no_param
        # => _C5hello8no_param_v
    end;
end;
```

# Parameters and Local variables

Mangling scheme: `_C<name's length><name>`