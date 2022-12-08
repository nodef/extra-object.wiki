Check if object has an entry.

> Similar: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [entries], [hasEntry], [randomEntry].<br>
> Similar: [keys], [values], [entries].

<br>

```javascript
function hasEntry(x, e, fc, fm)
// x:  an object
// e:  search entry ([k, v])
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: -3};
object.hasEntry(x, ['c', 3]);
// → false

object.hasEntry(x, ['c', 3], (a, b) => Math.abs(a) - Math.abs(b));
// → true

object.hasEntry(x, ['c', 3], null, v => Math.abs(v));
// → true
```

<br>
<br>


## References

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

[randomEntry]: https://github.com/nodef/extra-object/wiki/randomEntry
[entries]: https://github.com/nodef/extra-object/wiki/entries
[hasEntry]: https://github.com/nodef/extra-object/wiki/hasEntry

[has]: https://github.com/nodef/extra-object/wiki/has
[hasValue]: https://github.com/nodef/extra-object/wiki/hasValue
[hasSubset]: https://github.com/nodef/extra-object/wiki/hasSubset
[hasPath]: https://github.com/nodef/extra-object/wiki/hasPath
[keys]: https://github.com/nodef/extra-object/wiki/keys
[values]: https://github.com/nodef/extra-object/wiki/values
