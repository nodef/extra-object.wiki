Gets value at key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [get], [getAll], [getPath].<br>
> Similar: [hasPath], [getPath], [setPath$], [removePath$].<br>
> Similar: [get], [set], [remove].

```javascript
object.get(x, k);
// x: an object
// k: key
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

