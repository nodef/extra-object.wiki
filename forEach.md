Calls a function for each entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
object.forEach(x, fn, [ths]);
// x:   an object
// fn:  called function (v, k, x)
// ths: this argument
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: -3, d: -4};
object.forEach(x, v => console.log(v));
// 1
// 2
// -3
// -4
```

### references

- [Array.prototype.forEach: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)
- [array_walk: PHP](https://www.php.net/manual/en/function.array-walk.php)
- [Array.forEach: sugarjs](https://sugarjs.com/docs/#/ES5/Array/forEach)
- [foreach: @manuelstofer](https://www.npmjs.com/package/foreach)

[:running:]: https://npm.runkit.com/@extra-object/for-each
[:vhs:]: https://asciinema.org/a/339154
[:package:]: https://www.npmjs.com/package/@extra-object/for-each
[:moon:]: https://www.npmjs.com/package/@extra-object/for-each.min
[:ledger:]: https://unpkg.com/@extra-object/for-each/
