Check if all values satisfy a test.

> Similar: [some], [every].

<br>

```javascript
function every(x, ft)
// x:  an object
// ft: test function (v, k, x)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: -3, d: -4};
object.every(x, v => v > 0);
// → false

object.every(x, v => v > -10);
// → true
```

<br>
<br>


## References

- [Array.prototype.every: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/every)
- [all: Python](https://docs.python.org/3/library/functions.html#all)
- [Array.every: sugarjs](https://sugarjs.com/docs/#/Array/every)
- [Array.none: sugarjs](https://sugarjs.com/docs/#/Array/none)


[some]: https://github.com/nodef/extra-object/wiki/some
[every]: https://github.com/nodef/extra-object/wiki/every
