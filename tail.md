Get object without its first entry (default order).

> Similar: [head], [tail].

<br>

```javascript
function tail(x)
// x: an object
```

```javascript
const object = require('extra-object');

object.tail({a: 1, b: 2, c: 3});
// → { b: 2, c: 3 }

object.tail({a: 1});
// → {}
```

<br>
<br>


## References

- [Data.List.tail: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tail)
- [_.tail: lodash](https://lodash.com/docs/4.17.15#tail)


[head]: https://github.com/nodef/extra-object/wiki/head
[tail]: https://github.com/nodef/extra-object/wiki/tail
