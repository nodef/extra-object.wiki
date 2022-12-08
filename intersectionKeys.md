Obtain keys present in all objects.

> Similar: [intersectionKeys], [intersection].<br>
> Similar: [isDisjoint], [union], [intersection], [difference], [symmetricDifference].

<br>

```javascript
function intersectionKeys(...xs)
// xs: objects
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4};
var y = {b: 20, c: 30, e: 50};
object.intersectionKeys(x, y);
// → Set(2) { 'b', 'c' }
```

<br>
<br>


## References

- [Data.Set.intersection: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:intersection)
- [Set.intersection: Python](https://www.programiz.com/python-programming/methods/set/intersection)
- [_.intersection: lodash](https://lodash.com/docs/4.17.15#intersection)
- [_.intersectionBy: lodash](https://lodash.com/docs/4.17.15#intersectionBy)
- [_.intersectionWith: lodash](https://lodash.com/docs/4.17.15#intersectionWith)
- [Array.intersect: sugarjs](https://sugarjs.com/docs/#/Array/intersect)


[unionKeys]: https://github.com/nodef/extra-object/wiki/unionKeys
[intersectionKeys]: https://github.com/nodef/extra-object/wiki/intersectionKeys
[intersection]: https://github.com/nodef/extra-object/wiki/intersection
[isDisjoint]: https://github.com/nodef/extra-object/wiki/isDisjoint
[union]: https://github.com/nodef/extra-object/wiki/union
[difference]: https://github.com/nodef/extra-object/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-object/wiki/symmetricDifference
