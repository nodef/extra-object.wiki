Sets value at path in a nested object. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [set], [set$], [setPath$].<br>
> Similar: [hasPath], [getPath], [setPath$], [removePath$].<br>
> Similar: [get], [set], [remove].

```javascript
object.setPath$(x, p, v);
// x: a nested object (updated)
// p: path
// v: value
// --> x
```

```javascript
const object = require('extra-object');

var x = {a: {b: 2, c: 3}, d: 4};
object.setPath$(x, ['d'], 40);
// { a: { b: 2, c: 3 }, d: 40 }

x;
// { a: { b: 2, c: 3 }, d: 40 }

object.setPath$(x, ['a', 'b'], 20);
// { a: { b: 20, c: 3 }, d: 40 }

object.setPath$(x, ['a', 'b', 'c'], 30);
// { a: { b: 20, c: 3 }, d: 40 } (no effect)
```

### references

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

[set]: https://github.com/nodef/extra-object/wiki/set
[set$]: https://github.com/nodef/extra-object/wiki/set$
[setPath$]: https://github.com/nodef/extra-object/wiki/setPath$
[hasPath]: https://github.com/nodef/extra-object/wiki/hasPath
[getPath]: https://github.com/nodef/extra-object/wiki/getPath
[removePath$]: https://github.com/nodef/extra-object/wiki/removePath$
[get]: https://github.com/nodef/extra-object/wiki/get
[remove]: https://github.com/nodef/extra-object/wiki/remove
[:running:]: https://npm.runkit.com/@extra-object/set-path-update
[:vhs:]: https://asciinema.org/a/343844
[:package:]: https://www.npmjs.com/package/@extra-object/set-path-update
[:moon:]: https://www.npmjs.com/package/@extra-object/set-path-update.min
[:ledger:]: https://unpkg.com/@extra-object/set-path-update/
