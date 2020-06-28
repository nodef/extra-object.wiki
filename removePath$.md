Gets value at key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [remove], [remove$], [removePath$].<br>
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

