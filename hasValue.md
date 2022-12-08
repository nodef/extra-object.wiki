Check if object has a value.

> Similar: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [keys], [values], [entries].

<br>

```javascript
function hasValue(x, v, fc, fm)
// x:  an object
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: -3};
object.hasValue(x, 3);
// → false

object.hasValue(x, 3, (a, b) => Math.abs(a) - Math.abs(b));
// → true

object.hasValue(x, 3, null, v => Math.abs(v));
// → true
```

<br>
<br>


## References

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

[randomValue]: https://github.com/nodef/extra-object/wiki/value
[values]: https://github.com/nodef/extra-object/wiki/values
[hasValue]: https://github.com/nodef/extra-object/wiki/hasValue

[has]: https://github.com/nodef/extra-object/wiki/has
[hasEntry]: https://github.com/nodef/extra-object/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-object/wiki/hasSubset
[hasPath]: https://github.com/nodef/extra-object/wiki/hasPath
[keys]: https://github.com/nodef/extra-object/wiki/keys
[entries]: https://github.com/nodef/extra-object/wiki/entries
