Combines entries from objects, preferring last.

> Alternatives: [concat], [concat$].<br>
> Similar: [concat], [join].

<br>

```javascript
function concat$(x, ...ys)
// x:  an object (updated)
// ys: other objects
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2};
var y = {c: 3, d: 4};
object.concat$(x, y);
// → { a: 1, b: 2, c: 3, d: 4 }

x;
// → { a: 1, b: 2, c: 3, d: 4 }

var x = {a: 1, b: 2};
var z = {d: 40, e: 50};
object.concat$(x, y, z);
// → { a: 1, b: 2, c: 3, d: 40, e: 50 }
```

<br>
<br>


## References

- [Array.prototype.concat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat)
- [Array.add: sugarjs](https://sugarjs.com/docs/#/Array/add)


[concat]: https://github.com/nodef/extra-object/wiki/concat
[concat$]: https://github.com/nodef/extra-object/wiki/concat$
[join]: https://github.com/nodef/extra-object/wiki/join
