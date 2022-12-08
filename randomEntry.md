Pick an arbitrary entry.

> Similar: [entries], [hasEntry], [randomEntry].<br>
> Similar: [keys], [values], [entries].

<br>

```javascript
function randomEntry(x, fr)
// x:  an object
// fr: random number generator ([0, 1))
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3};
object.randomEntry(x);
// → [ 'c', 3 ]

object.randomEntry(x);
// → [ 'b', 2 ]
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[randomEntry]: https://github.com/nodef/extra-object/wiki/randomEntry
[entries]: https://github.com/nodef/extra-object/wiki/entries
[hasEntry]: https://github.com/nodef/extra-object/wiki/hasEntry
[keys]: https://github.com/nodef/extra-object/wiki/keys
[values]: https://github.com/nodef/extra-object/wiki/values
