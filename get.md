Gets value at key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [get], [set], [remove].

```javascript
array.get(x, i);
// x: an array
// i: index (-ve: from right)
```

```javascript
const object = require('extra-object');

var x = {a: 2, b: 4, c: 6, d: 8};
object.get(x, 'b');
// 4

object.get(x, 'd');
// 8
```

### references

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

[:running:]: https://npm.runkit.com/@extra-object/get
[:vhs:]: https://asciinema.org/a/338663
[:package:]: https://www.npmjs.com/package/@extra-object/get
[:moon:]: https://www.npmjs.com/package/@extra-object/get.min
[:ledger:]: https://unpkg.com/@extra-object/get/
