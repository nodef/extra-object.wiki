Updates values based on map function. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [map], [map$].<br>
> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

```javascript
array.map(x, fn, [ths]);
// x:   an array
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4};
object.map$(x, v => v * 2);
// { a: 2, b: 4, c: 6, d: 8 }

x;
// { a: 2, b: 4, c: 6, d: 8 }
```

### references

- [Data.List.map: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:map)
- [Array.prototype.map: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
- [array_map: PHP](https://www.php.net/manual/en/function.array-map.php)
- [Array.map: sugarjs](https://sugarjs.com/docs/#/Array/map)
- [filter-collection: @dimd13](https://www.npmjs.com/package/filter-collection)

[:running:]: https://npm.runkit.com/@extra-object/map-update
[:vhs:]: https://asciinema.org/a/338664
[:package:]: https://www.npmjs.com/package/@extra-object/map-update
[:moon:]: https://www.npmjs.com/package/@extra-object/map-update.min
[:ledger:]: https://unpkg.com/@extra-object/map-update/
