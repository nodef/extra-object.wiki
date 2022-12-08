Find smallest and largest values.

> Similar: [range], [rangeEntries].<br>
> Similar: [min], [max], [range]

<br>

```javascript
function range(x, fc, fm)
// x:  a map
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: -3, d: -4};
object.range(x);
// → [ -4, 2 ]

object.range(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [ 1, -4 ]

object.range(x, null, v => Math.abs(v));
// → [ 1, -4 ]
```

<br>
<br>


## References

- [range: MATLAB](https://www.mathworks.com/help/stats/range.html)


[min]: https://github.com/nodef/extra-object/wiki/min
[max]: https://github.com/nodef/extra-object/wiki/max
[range]: https://github.com/nodef/extra-object/wiki/range
[rangeEntries]: https://github.com/nodef/extra-object/wiki/rangeEntries
