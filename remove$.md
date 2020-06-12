Deletes an entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [remove], [remove$].<br>
> Similar: [get], [set], [remove].

```javascript
array.set(x, i, v);
// x: an array
// i: index
// v: value
```

```javascript
const object = require('extra-object');

var x = {a: 2, b: 4, c: 6, d: 8};
object.remove$(x, 'b');
// { a: 2, c: 6, d: 8 }

x;
// { a: 2, c: 6, d: 8 }

var x = {a: 2, b: 4, c: 6, d: 8};
object.remove$(x, 'd');
// { a: 2, b: 4, c: 6 }
```

### references

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))

[:running:]: https://npm.runkit.com/@extra-object/remove-update
[:vhs:]: https://asciinema.org/a/338666
[:package:]: https://www.npmjs.com/package/@extra-object/remove-update
[:moon:]: https://www.npmjs.com/package/@extra-object/remove-update.min
[:ledger:]: https://unpkg.com/@extra-object/remove-update/
