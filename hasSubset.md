Check if object has a subset.

> Similar: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [subsets], [hasSubset], [randomSubset].

<br>

```javascript
function hasSubset(x, y, fc, fm)
// x:  an object
// y:  search subset
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4};
var y = {b: 2, d: 4};
object.hasSubset(x, y);
// → true

var y = {b: -2, d: -4};
object.hasSubset(x, y);
// → false

object.hasSubset(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// → true

object.hasSubset(x, y, null, v => Math.abs(v));
// → true
```

<br>
<br>


## References

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)

[randomSubset]: https://github.com/nodef/extra-object/wiki/randomSubset
[subsets]: https://github.com/nodef/extra-object/wiki/subsets
[hasSubset]: https://github.com/nodef/extra-object/wiki/hasSubset

[has]: https://github.com/nodef/extra-object/wiki/has
[hasValue]: https://github.com/nodef/extra-object/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-object/wiki/hasEntry
[hasPath]: https://github.com/nodef/extra-object/wiki/hasPath
