Pick an arbitrary subset.

> Similar: [subsets], [hasSubset], [randomSubset].

<br>

```javascript
function randomSubset(x, n, fr)
// x:  an object
// n:  number of entries [-1 ⇒ any]
// fr: random number generator ([0, 1))
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4};
object.subset(x);
// → { a: 1 }

object.subset(x, 3);
// → { a: 1, b: 2, d: 4 }

object.subset(x, 2);
// → { b: 2, d: 4 }
```

<br>
<br>


## References

- [shuffle: PHP](https://www.php.net/manual/en/function.shuffle.php)
- [shuffle-seed: @webcaetano](https://www.npmjs.com/package/shuffle-seed)
- [shuffle-array: @pazguille](https://www.npmjs.com/package/shuffle-array)
- [Seeding the random number generator in Javascript](https://stackoverflow.com/a/47593316/1413259)

[randomSubset]: https://github.com/nodef/extra-object/wiki/randomSubset
[subsets]: https://github.com/nodef/extra-object/wiki/subsets
[hasSubset]: https://github.com/nodef/extra-object/wiki/hasSubset
