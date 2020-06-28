Checks if nested object has a path. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [hasPath], [getPath], [setPath$], [removePath$].

```javascript
object.hasPath(x, p);
// x: a nested object
// p: path
```

```javascript
const object = require('extra-object');

var x = {a: {b: 2, c: 3}, d: 4};
object.hasPath(x, ['d']);
// true

object.hasPath(x, ['a', 'b']);
// true

object.hasPath(x, ['a', 'b', 'c']);
// false
```

### references

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

[has]: https://github.com/nodef/extra-object/wiki/has
[hasValue]: https://github.com/nodef/extra-object/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-object/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-object/wiki/hasSubset
[hasPath]: https://github.com/nodef/extra-object/wiki/hasPath
[getPath]: https://github.com/nodef/extra-object/wiki/getPath
[setPath$]: https://github.com/nodef/extra-object/wiki/setPath$
[removePath$]: https://github.com/nodef/extra-object/wiki/removePath$
[:running:]: https://npm.runkit.com/@extra-object/has-path
[:vhs:]: https://asciinema.org/a/343842
[:package:]: https://www.npmjs.com/package/@extra-object/has-path
[:moon:]: https://www.npmjs.com/package/@extra-object/has-path.min
[:ledger:]: https://unpkg.com/@extra-object/has-path/
