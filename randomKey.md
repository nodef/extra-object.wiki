Pick an arbitrary key.

> Similar: [keys], [has], [randomKey].<br>
> Similar: [keys], [values], [entries].

<br>

```javascript
function randomKey(x, fr)
// x:  an object
// fr: random number generator ([0, 1))
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3};
object.randomKey(x);
// → 'c'

object.randomKey(x);
// → 'b'
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)


[randomKey]: https://github.com/nodef/extra-object/wiki/randomKey
[keys]: https://github.com/nodef/extra-object/wiki/keys
[has]: https://github.com/nodef/extra-object/wiki/has
[values]: https://github.com/nodef/extra-object/wiki/values
[entries]: https://github.com/nodef/extra-object/wiki/entries
