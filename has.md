Checks if object has a key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [key], [keys], [has].

```javascript
object.has(x, k);
// x: an object
// k: key?
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: -3};
object.has(x, 'd');
// false

object.has(x, 'c');
// true
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

