Set value at specified key.

> Alternatives: [set], [set$].<br>
> Similar: [set], [setPath$].<br>
> Similar: [get], [set], [swap], [remove].

<br>

```javascript
function set$(x, k, v)
// x: an object (updated)
// k: key
// v: value
```

```javascript
const object = require('extra-object');

var x = {a: 2, b: 4, c: 6, d: 8};
object.set$(x, 'b', 40);
// → { a: 2, b: 40, c: 6, d: 8 }

x;
// → { a: 2, b: 40, c: 6, d: 8 }

var x = {a: 2, b: 4, c: 6, d: 8};
object.set$(x, 'd', 80);
// → { a: 2, b: 4, c: 6, d: 80 }
```

<br>
<br>


## References

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))


[set]: https://github.com/nodef/extra-object/wiki/set
[set$]: https://github.com/nodef/extra-object/wiki/set$
[get]: https://github.com/nodef/extra-object/wiki/get
[remove]: https://github.com/nodef/extra-object/wiki/remove
[setPath$]: https://github.com/nodef/extra-object/wiki/setPath$
[swap]: https://github.com/nodef/extra-object/wiki/swap
