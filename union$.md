Obtain entries present in any object.

> Alternatives: [union], [union$].<br>
> Similar: [unionKeys], [union].<br>
> Similar: [isDisjoint], [union], [intersection], [difference], [symmetricDifference].

<br>

```javascript
function union$(x, y, fc)
// x:  an object (updated)
// y:  another object
// fc: combine function (a, b)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3};
var y = {b: 20, c: 30, d: 40};
object.union$(x, y);
// → { a: 1, b: 2, c: 3, d: 40 }

x;
// → { a: 1, b: 2, c: 3, d: 40 }

var x = {a: 1, b: 2, c: 3};
object.union$(x, y, (a, b) => b);
// → { a: 1, b: 20, c: 30, d: 40 }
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


[union]: https://github.com/nodef/extra-object/wiki/union
[union$]: https://github.com/nodef/extra-object/wiki/union$
[intersection]: https://github.com/nodef/extra-object/wiki/intersection
[difference]: https://github.com/nodef/extra-object/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-object/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-object/wiki/isDisjoint
[unionKeys]: https://github.com/nodef/extra-object/wiki/unionKeys
