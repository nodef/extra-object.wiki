Obtain entries not present in both objects.

> Alternatives: [symmetricDifference], [symmetricDifference$].<br>
> Similar: [isDisjoint], [union], [intersection], [difference], [symmetricDifference].

<br>

```javascript
function symmetricDifference$(x, y)
// x: an object (updated)
// y: another object
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4};
var y = {c: 30, d: 40, e: 50, f: 60};
object.symmetricDifference$(x, y);
// → { a: 1, b: 2, e: 50, f: 60 }

x;
// → { a: 1, b: 2, e: 50, f: 60 }

var x = {a: 1, b: 2, c: 3, d: 4};
var y = {d: 40, e: 50, f: 60};
object.symmetricDifference$(x, y);
// → { a: 1, b: 2, c: 3, e: 50, f: 60 }
```

<br>
<br>


## References

- [Data.List.\\: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:-92--92-)
- [Data.Set.difference: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:difference)
- [Set.difference: Python](https://www.programiz.com/python-programming/methods/set/difference)
- [_.difference: lodash](https://lodash.com/docs/4.17.15#difference)
- [_.differenceBy: lodash](https://lodash.com/docs/4.17.15#differenceBy)
- [_.differenceWith: lodash](https://lodash.com/docs/4.17.15#differenceWith)
- [Array.remove: sugarjs](https://sugarjs.com/docs/#/Array/remove)

[union]: https://github.com/nodef/extra-object/wiki/union
[intersection]: https://github.com/nodef/extra-object/wiki/intersection
[difference]: https://github.com/nodef/extra-object/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-object/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-object/wiki/isDisjoint
[symmetricDifference$]: https://github.com/nodef/extra-object/wiki/symmetricDifference$
