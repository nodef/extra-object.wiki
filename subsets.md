Lists all possible subsets. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [subobject], [subobjects], [isSubobject].

```javascript
object.subsets(x, [n]);
// x: an object
// n: number of entries (-1 => any)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2};
[...object.subsets(x)];
// [ {}, { a: 1 }, { b: 2 }, { a: 1, b: 2 } ]

var x = {a: 1, b: 2, c: 3};
[...object.subsets(x)];
// [
//   {},
//   { a: 1 },
//   { b: 2 },
//   { a: 1, b: 2 },
//   { c: 3 },
//   { a: 1, c: 3 },
//   { b: 2, c: 3 },
//   { a: 1, b: 2, c: 3 }
// ]
```

### references

- [Data.List.subsequences: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:subsequences)

[subobject]: https://github.com/nodef/extra-object/wiki/subobject
[subobjects]: https://github.com/nodef/extra-object/wiki/subobjects
[isSubobject]: https://github.com/nodef/extra-object/wiki/isSubobject
[:running:]: https://npm.runkit.com/@extra-object/subsets
[:vhs:]: https://asciinema.org/a/341149
[:package:]: https://www.npmjs.com/package/@extra-object/subsets
[:moon:]: https://www.npmjs.com/package/@extra-object/subsets.min
[:ledger:]: https://unpkg.com/@extra-object/subsets/
