List cartesian product of objects.

> Similar: [cartesianProduct], [zip].

<br>

```javascript
function cartesianProduct(xs, fm)
// xs: objects
// fm: map function (vs)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3};
var y = {d: 10, e: 20};
[...object.cartesianProduct([x, y])];
// → [
// →   { a: 1, d: 10 },
// →   { a: 1, e: 20 },
// →   { b: 2, d: 10 },
// →   { b: 2, e: 20 },
// →   { c: 3, d: 10 },
// →   { c: 3, e: 20 }
// → ]

[...object.cartesianProduct([x, y], a => object.max(a))];
// → [ 10, 20, 10, 20, 10, 20 ]
```

<br>
<br>


## References

- [Data.Set.cartesianProduct: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:cartesianProduct)
- [List-Extra.cartesianProduct: elm](https://package.elm-lang.org/packages/elm-community/list-extra/latest/List-Extra#cartesianProduct)
- [itertools.product: Python](https://docs.python.org/3/library/itertools.html#itertools.product)
- [Guava.Lists: Java](https://guava.dev/releases/23.5-jre/api/docs/com/google/common/collect/Lists.html#cartesianProduct-java.util.List-)
- [fast-cartesian-product: @fisker](https://www.npmjs.com/package/fast-cartesian-product)
- [cartesian-product: @izaakschroeder](https://www.npmjs.com/package/cartesian-product)
- [cartesian: @alexindigo](https://www.npmjs.com/package/cartesian)


[cartesianProduct]: https://github.com/nodef/extra-object/wiki/cartesianProduct
[zip]: https://github.com/nodef/extra-object/wiki/zip
