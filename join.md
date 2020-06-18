Joins entries together. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
map.join(x, [sep], [asc]);
// x:   a map
// sep: separator (,)
// asc: associator (=)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3};
object.join(x);
// 'a=1,b=2,c=3'

object.join(x, ', ', ' => ');
// 'a => 1, b => 2, c => 3'
```

### references

- [Array.prototype.join: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)

