Obtain entries present in both objects.

> Alternatives: [intersection], [intersection$].<br>
> Similar: [intersectionKeys], [intersection].<br>
> Similar: [isDisjoint], [union], [intersection], [difference], [symmetricDifference].

<br>

```javascript
function intersection$(x, y, fc)
// x:  an object (updated)
// y:  another object
// fc: combine function (a, b)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4};
var y = {b: 20, c: 30, e: 50};
object.intersection$(x, y);
// → { b: 2, c: 3 }

x;
// → { b: 2, c: 3 }

var x = {a: 1, b: 2, c: 3, d: 4};
object.intersection$(x, y, (a, b) => b);
// → { b: 20, c: 30 }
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

[union]: https://github.com/nodef/extra-object/wiki/union
[intersection]: https://github.com/nodef/extra-object/wiki/intersection
[difference]: https://github.com/nodef/extra-object/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-object/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-object/wiki/isDisjoint
[intersection$]: https://github.com/nodef/extra-object/wiki/intersection$
[intersectionKeys]: https://github.com/nodef/extra-object/wiki/intersectionKeys
