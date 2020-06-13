Calls a function for each value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
map.forEach(x, fn, [ths]);
// x:   a map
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
