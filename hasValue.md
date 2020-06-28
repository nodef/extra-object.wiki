Checks if object has a value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [value], [values], [hasValue].

```javascript
object.hasValue(x, v, [fc], [fm]);
// x:  an object
// v:  value?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: -3};
object.hasValue(x, 3);
// false

object.hasValue(x, 3, (a, b) => Math.abs(a) - Math.abs(b));
// true

object.hasValue(x, 3, null, v => Math.abs(v));
// true
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

