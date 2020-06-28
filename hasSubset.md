Checks if object has a subset. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [subset], [subsets], [hasSubset].

```javascript
object.hasSubset(x, y, [fc], [fm]);
// x:  an object
// y:  subset?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4};
var y = {b: 2, d: 4};
object.hasSubset(x, y);
// true

var y = {b: -2, d: -4};
object.hasSubset(x, y);
// false

object.hasSubset(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// true

object.hasSubset(x, y, null, v => Math.abs(v));
// true
```

### references

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)

[subset]: https://github.com/nodef/extra-object/wiki/subset
[subsets]: https://github.com/nodef/extra-object/wiki/subsets
[hasSubset]: https://github.com/nodef/extra-object/wiki/hasSubset
[:running:]: https://npm.runkit.com/@extra-object/has-subset
[:vhs:]: https://asciinema.org/a/343837
[:package:]: https://www.npmjs.com/package/@extra-object/has-subset
[:moon:]: https://www.npmjs.com/package/@extra-object/has-subset.min
[:ledger:]: https://unpkg.com/@extra-object/has-subset/
[has]: https://github.com/nodef/extra-object/wiki/has
[hasValue]: https://github.com/nodef/extra-object/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-object/wiki/hasEntry
[hasPath]: https://github.com/nodef/extra-object/wiki/hasPath
