Find smallest entry.

> Similar: [min], [minEntry].<br>
> Similar: [min], [max], [range]

<br>

```javascript
function minEntry(x, fc, fm)
// x:  an object
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: -3, d: -4};
object.minEntry(x);
// → [ 'd', -4 ]

object.minEntry(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [ 'a', 1 ]

object.minEntry(x, null, v => Math.abs(v));
// → [ 'a', 1 ]
```

<br>
<br>


## References

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)
- [Array.min: sugarjs](https://sugarjs.com/docs/#/Array/min)


[min]: https://github.com/nodef/extra-object/wiki/min
[max]: https://github.com/nodef/extra-object/wiki/max
[range]: https://github.com/nodef/extra-object/wiki/range
[minEntry]: https://github.com/nodef/extra-object/wiki/minEntry
