Segregate entries by test result.

> Similar: [partition], [partitionAs].<br>
> Similar: [partition], [chunk].

<br>

```javascript
function partition(x, ft)
// x:  an object
// ft: test function (v, k, x)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4};
object.partition(x, v => v % 2 == 0);
// → [ { b: 2, d: 4 }, { a: 1, c: 3 } ]

var x = {a: 1, b: 2, c: 3, d: 4, e: 5};
object.partition(x, v => v % 2 == 1);
// → [ { a: 1, c: 3, e: 5 }, { b: 2, d: 4 } ]
```

<br>
<br>


## References

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)


[partition]: https://github.com/nodef/extra-object/wiki/partition
[partitionAs]: https://github.com/nodef/extra-object/wiki/partitionAs
[chunk]: https://github.com/nodef/extra-object/wiki/chunk
