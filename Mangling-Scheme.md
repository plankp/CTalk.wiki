All definitions in CTalk (including unique ones) are mangled. Visibility of definition does not produce a different
mangling scheme.

# Labels

Mangling scheme: `_T<name>`

# Types

Primitives are not mangled.

Mangling scheme (for non-primitives): `_C<nsDepth + 1>(<nsFragment><nsFragment's length>)*<name><name's length>`

For example:

```
module ext::coord
    struct Vector3f
        # => _C3ext3coord5Vector3f8
    end;
end;
```

# Function and Macros

Mangling scheme: `_C<nsDepth>(<nsFragment><nsFragment's length>)*<name>(_<paramName>)*`

For example:

```
module hello
    export function copy src: [int], dest: [int]
        # => _C1hello5copy_src_dest
    end;
    export function no_param
        # => _C1hello5no_param
    end;
end;
```

# Parameters and Local variables

There is no requirement, this implementation uses `_C0<name>`.