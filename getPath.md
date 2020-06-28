Gets value at path in a nested object. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [get], [getAll], [getPath].<br>
> Similar: [hasPath], [getPath], [setPath$], [removePath$].<br>
> Similar: [get], [set], [remove].

```javascript
object.getPath(x, p);
// x: a nested object
// p: path
```

```javascript
const object = require('extra-object');

var x = {a: {b: 2, c: 3}, d: 4};
object.getPath(x, ['d']);
// 4

object.getPath(x, ['a', 'b']);
// 2

object.getPath(x, ['a', 'b', 'c']);
// undefined
```

### references

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

[get]: https://github.com/nodef/extra-object/wiki/get
[getAll]: https://github.com/nodef/extra-object/wiki/getAll
[getPath]: https://github.com/nodef/extra-object/wiki/getPath
[hasPath]: https://github.com/nodef/extra-object/wiki/hasPath
[setPath$]: https://github.com/nodef/extra-object/wiki/setPath$
[removePath$]: https://github.com/nodef/extra-object/wiki/removePath$
[set]: https://github.com/nodef/extra-object/wiki/set
[remove]: https://github.com/nodef/extra-object/wiki/remove
[:running:]: https://npm.runkit.com/@extra-object/get-path
[:vhs:]: https://asciinema.org/a/343841
[:package:]: https://www.npmjs.com/package/@extra-object/get-path
[:moon:]: https://www.npmjs.com/package/@extra-object/get-path.min
[:ledger:]: https://unpkg.com/@extra-object/get-path/
