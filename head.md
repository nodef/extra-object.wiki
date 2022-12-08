Gets first entry from object (default order).

> Similar: [head], [tail].

<br>

```javascript
function head(x, ed)
// x:  an object
// ed: default entry
```

```javascript
const object = require('extra-object');

object.head({a: 1, b: 2, c: 3});
// → [ 'a', 1 ]

object.head({});
// → [ null, undefined ]
```

<br>
<br>


## References

- [Data.List.head: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:head)
- [_.head: lodash](https://lodash.com/docs/4.17.15#head)
- [Array.first: sugarjs](https://sugarjs.com/docs/#/Array/first)


[head]: https://github.com/nodef/extra-object/wiki/head
[tail]: https://github.com/nodef/extra-object/wiki/tail
