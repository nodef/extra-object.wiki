Joins entries together. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
object.join(x, [sep], [asc]);
// x:   an object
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

[:running:]: https://npm.runkit.com/@extra-object/join
[:vhs:]: https://asciinema.org/a/340871
[:package:]: https://www.npmjs.com/package/@extra-object/join
[:moon:]: https://www.npmjs.com/package/@extra-object/join.min
[:ledger:]: https://unpkg.com/@extra-object/join/
