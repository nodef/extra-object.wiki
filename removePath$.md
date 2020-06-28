Removes value at path in a nested object. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [remove], [remove$], [removePath$].<br>
> Similar: [hasPath], [getPath], [setPath$], [removePath$].<br>
> Similar: [get], [set], [remove].

```javascript
object.removePath$(x, p);
// x: a nested object (updated)
// p: path
// --> x
```

```javascript
const object = require('extra-object');

var x = {a: {b: 2, c: 3}, d: 4};
object.removePath$(x, ['d'], 40);
// { a: { b: 2, c: 3 } }

x;
// { a: { b: 2, c: 3 } }

object.removePath$(x, ['a', 'b'], 20);
// { a: { c: 3 } }

object.removePath$(x, ['a', 'b', 'c'], 30);
// { a: { c: 3 } }
```

### references

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

[remove]: https://github.com/nodef/extra-object/wiki/remove
[remove$]: https://github.com/nodef/extra-object/wiki/remove$
[removePath$]: https://github.com/nodef/extra-object/wiki/removePath$
[hasPath]: https://github.com/nodef/extra-object/wiki/hasPath
[getPath]: https://github.com/nodef/extra-object/wiki/getPath
[setPath$]: https://github.com/nodef/extra-object/wiki/setPath$
[get]: https://github.com/nodef/extra-object/wiki/get
[set]: https://github.com/nodef/extra-object/wiki/set
[:running:]: https://npm.runkit.com/@extra-object/remove-path-update
[:vhs:]: https://asciinema.org/a/343843
[:package:]: https://www.npmjs.com/package/@extra-object/remove-path-update
[:moon:]: https://www.npmjs.com/package/@extra-object/remove-path-update.min
[:ledger:]: https://unpkg.com/@extra-object/remove-path-update/
