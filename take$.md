Keep first n entries only (default order).

> Alternatives: [take], [take$].<br>
> Similar: [take], [drop].

<br>

```javascript
function take$(x, n)
// x: an object (updated)
// n: number of entries [1]
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4, e: 5};
object.take$(x, 2);
// → { a: 1, b: 2 }

x;
// → { a: 1, b: 2 }

var x = {a: 1, b: 2, c: 3, d: 4, e: 5};
object.take$(x, 3);
// → { a: 1, b: 2, c: 3 }
```

<br>
<br>


## References

- [Data.List.take: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:take)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [_.take: lodash](https://lodash.com/docs/4.17.15#take)
- [Array.to: sugarjs](https://sugarjs.com/docs/#/Array/to)


[take]: https://github.com/nodef/extra-object/wiki/take
[take$]: https://github.com/nodef/extra-object/wiki/take$
[drop]: https://github.com/nodef/extra-object/wiki/drop
