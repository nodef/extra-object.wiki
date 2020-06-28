Gets value at key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [set], [set$], [setPath$].<br>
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

