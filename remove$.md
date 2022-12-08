Remove an entry from object.

> Alternatives: [remove], [remove$].<br>
> Similar: [remove], [removePath$].<br>
> Similar: [get], [set], [swap], [remove].

<br>

```javascript
function remove$(x, k)
// x: an object (updated)
// k: key
```

```javascript
const object = require('extra-object');

var x = {a: 2, b: 4, c: 6, d: 8};
object.remove$(x, 'b');
// → { a: 2, c: 6, d: 8 }

x;
// → { a: 2, c: 6, d: 8 }

var x = {a: 2, b: 4, c: 6, d: 8};
object.remove$(x, 'd');
// → { a: 2, b: 4, c: 6 }
```

<br>
<br>


## References

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))


[remove]: https://github.com/nodef/extra-object/wiki/remove
[remove$]: https://github.com/nodef/extra-object/wiki/remove$
[get]: https://github.com/nodef/extra-object/wiki/get
[set]: https://github.com/nodef/extra-object/wiki/set
[removePath$]: https://github.com/nodef/extra-object/wiki/removePath$
[swap]: https://github.com/nodef/extra-object/wiki/swap
