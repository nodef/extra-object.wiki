Checks if object has an entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [entry], [entries], [hasEntry].

```javascript
object.hasEntry(x, e, [fc], [fm]);
// x:  an object
// e:  entry?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: -3};
object.hasEntry(x, ['c', 3]);
// false

object.hasEntry(x, ['c', 3], (a, b) => Math.abs(a) - Math.abs(b));
// true

object.hasEntry(x, ['c', 3], null, v => Math.abs(v));
// true
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

[entry]: https://github.com/nodef/extra-object/wiki/entry
[entries]: https://github.com/nodef/extra-object/wiki/entries
[hasEntry]: https://github.com/nodef/extra-object/wiki/hasEntry
[:running:]: https://npm.runkit.com/@extra-object/has-entry
[:vhs:]: https://asciinema.org/a/343836
[:package:]: https://www.npmjs.com/package/@extra-object/has-entry
[:moon:]: https://www.npmjs.com/package/@extra-object/has-entry.min
[:ledger:]: https://unpkg.com/@extra-object/has-entry/
[has]: https://github.com/nodef/extra-object/wiki/has
[hasValue]: https://github.com/nodef/extra-object/wiki/hasValue
[hasSubset]: https://github.com/nodef/extra-object/wiki/hasSubset
[hasPath]: https://github.com/nodef/extra-object/wiki/hasPath
