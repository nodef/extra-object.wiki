Check if object has a key.

> Similar: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [keys], [has], [randomKey].<br>
> Similar: [keys], [values], [entries].

<br>

```javascript
function has(x, k)
// x: an object
// k: search key
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: -3};
object.has(x, 'd');
// → false

object.has(x, 'c');
// → true
```

<br>
<br>


## References

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

[randomKey]: https://github.com/nodef/extra-object/wiki/randomKey
[keys]: https://github.com/nodef/extra-object/wiki/keys
[has]: https://github.com/nodef/extra-object/wiki/has

[hasValue]: https://github.com/nodef/extra-object/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-object/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-object/wiki/hasSubset
[hasPath]: https://github.com/nodef/extra-object/wiki/hasPath
[values]: https://github.com/nodef/extra-object/wiki/values
[entries]: https://github.com/nodef/extra-object/wiki/entries
