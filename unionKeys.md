Obtain keys present in any object.

> Similar: [unionKeys], [union].<br>
> Similar: [isDisjoint], [union], [intersection], [difference], [symmetricDifference].

<br>

```javascript
function unionKeys(...xs)
// xs: objects
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4};
var y = {b: 20, c: 30, e: 50};
object.unionKeys(x, y);
// → Set(5) { 'a', 'b', 'c', 'd', 'e' }
```

<br>
<br>


## References

- [Data.Set.union: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:union)
- [Set.union: Python](https://www.programiz.com/python-programming/methods/set/union)
- [_.union: lodash](https://lodash.com/docs/4.17.15#union)
- [_.unionBy: lodash](https://lodash.com/docs/4.17.15#unionBy)
- [_.unionWith: lodash](https://lodash.com/docs/4.17.15#unionWith)
- [Array.union: sugarjs](https://sugarjs.com/docs/#/Array/union)


[unionKeys]: https://github.com/nodef/extra-object/wiki/unionKeys
[intersectionKeys]: https://github.com/nodef/extra-object/wiki/intersectionKeys
[union]: https://github.com/nodef/extra-object/wiki/union
[isDisjoint]: https://github.com/nodef/extra-object/wiki/isDisjoint
[intersection]: https://github.com/nodef/extra-object/wiki/intersection
[difference]: https://github.com/nodef/extra-object/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-object/wiki/symmetricDifference
