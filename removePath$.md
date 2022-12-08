Remove value at path in a nested object.

> Similar: [hasPath], [getPath], [removePath$].<br>
> Similar: [get], [set], [swap], [remove].

<br>

```javascript
function removePath$(x, p)
// x: a nested object (updated)
// p: path
```

```javascript
const object = require('extra-object');

var x = {a: {b: 2, c: 3}, d: 4};
object.removePath$(x, ['d']);
// → { a: { b: 2, c: 3 } }

x;
// → { a: { b: 2, c: 3 } }

object.removePath$(x, ['a', 'b']);
// → { a: { c: 3 } }

object.removePath$(x, ['a', 'b', 'c']);
// → { a: { c: 3 } }
```

<br>
<br>


## References

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

[remove]: https://github.com/nodef/extra-object/wiki/remove
[remove$]: https://github.com/nodef/extra-object/wiki/remove$
[removePath$]: https://github.com/nodef/extra-object/wiki/removePath$
[hasPath]: https://github.com/nodef/extra-object/wiki/hasPath
[getPath]: https://github.com/nodef/extra-object/wiki/getPath
[setPath$]: https://github.com/nodef/extra-object/wiki/setPath$
[get]: https://github.com/nodef/extra-object/wiki/get
[set]: https://github.com/nodef/extra-object/wiki/set
[swap]: https://github.com/nodef/extra-object/wiki/swap
