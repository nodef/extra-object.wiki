Gets values at keys. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [get], [getAll], [getPath].<br>
> Similar: [get], [set], [remove].

```javascript
object.getAll(x, ks);
// x:  an object
// ks: keys
```

```javascript
const object = require('extra-object');

var x = {a: 2, b: 4, c: 6, d: 8};
object.getAll(x, ['b', 'c']);
// [ 4, 6 ]

object.getAll(x, ['e']);
// [ undefined ]
```

### references

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

[:running:]: https://npm.runkit.com/@extra-object/get
[:package:]: https://www.npmjs.com/package/@extra-object/get
[:moon:]: https://www.npmjs.com/package/@extra-object/get.min
[:ledger:]: https://unpkg.com/@extra-object/get/
[get]: https://github.com/nodef/extra-object/wiki/get
[set]: https://github.com/nodef/extra-object/wiki/set
[remove]: https://github.com/nodef/extra-object/wiki/remove
[getAll]: https://github.com/nodef/extra-object/wiki/getAll
[:running:]: https://npm.runkit.com/@extra-object/get-all
[:vhs:]: https://asciinema.org/a/340869
[:package:]: https://www.npmjs.com/package/@extra-object/get-all
[:moon:]: https://www.npmjs.com/package/@extra-object/get-all.min
[:ledger:]: https://unpkg.com/@extra-object/get-all/
[getPath]: https://github.com/nodef/extra-object/wiki/getPath
