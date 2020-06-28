Checks if object has a key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [key], [keys], [has].

```javascript
object.has(x, k);
// x: an object
// k: key?
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: -3};
object.has(x, 'd');
// false

object.has(x, 'c');
// true
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

[key]: https://github.com/nodef/extra-object/wiki/key
[keys]: https://github.com/nodef/extra-object/wiki/keys
[has]: https://github.com/nodef/extra-object/wiki/has
[:running:]: https://npm.runkit.com/@extra-object/has
[:vhs:]: https://asciinema.org/a/343835
[:package:]: https://www.npmjs.com/package/@extra-object/has
[:moon:]: https://www.npmjs.com/package/@extra-object/has.min
[:ledger:]: https://unpkg.com/@extra-object/has/
[hasValue]: https://github.com/nodef/extra-object/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-object/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-object/wiki/hasSubset
[hasPath]: https://github.com/nodef/extra-object/wiki/hasPath
