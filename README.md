# path-value-extractor-tools

Extract a value from a nested object given a dot-or-bracket path string, returning
both the value and a boolean indicating whether the path actually existed.

```js
import { extractValue } from "path-value-extractor-tools";

const result = extractValue("users[0].name", { users: [{ name: "Ada" }] });
// { value: "Ada", exists: true }

const missing = extractValue("users[5].name", { users: [{ name: "Ada" }] });
// { value: undefined, exists: false }
```

Exports: `extractValue(path, root)` (default entry point), plus `parsePath(path)` and
`resolvePath(root, segments)` from `./core.js`.

## Why

`obj?.a?.b` tells you the value is undefined; it does not tell you whether `b` was
missing versus present-but-undefined. This library gives you an `exists` flag so you
can tell the two apart, which matters when null/undefined are themselves meaningful
values.

## Path syntax

`a.b.c`, `a[0].b`, `a['foo'].b[2]`, `a["weird.key"]`, and `a[foo].b` are all accepted.
Quotes are optional for non-numeric bracket keys so `a[foo]` is equivalent to
`a['foo']`. Use quotes when the key contains `.` or `[`.

Numeric indices become real numbers. A bracket key is treated as a numeric index if its
content is digits (optionally leading `-`); everything else is a string.

## Awkward edges

- A path that walks into `null` or a primitive reports `exists: false`. `null` is
treated as absent, not as "present but null". If you need the "present but null" case,
fetch the parent with a shorter path and read the property yourself.
- `exists` uses `hasOwnProperty`, so inherited properties on a plain object are treated
as missing. Arrays use range-checked integer indexing.

## Performance

The window keeps a bounded buffer, so `push` is constant time and memory does not
grow with the length of the stream. `peak` and `trough` are linear in the window
size, which is the trade that keeps `push` cheap.

## Design notes

The window stores values eagerly rather than keeping running aggregates. Running
sums drift with floating point over long streams, and recomputing from a small
buffer is cheap enough that the drift is not worth the speed.

## Limitations

Values are coerced to floats, so very large integers lose precision. If you need
exact integer aggregates over a window, this is the wrong tool.

## Contributing

Issues and pull requests are welcome. Please keep the dependency list empty —
that constraint is the point of the project, not an oversight.

