Keep entries which pass a test.

> Alternatives: [filter], [filter$].<br>
> Similar: [filter], [filterAt].<br>
> Similar: [map], [reduce], [filter], [reject].

<br>

```javascript
function filter$(x, ft)
// x:  an object (updated)
// ft: test function (v, k, x)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4, e: 5};
object.filter$(x, v => v % 2 === 1);
// → { a: 1, c: 3, e: 5 }

x;
// → { a: 1, c: 3, e: 5 }

var x = {a: 1, b: 2, c: 3, d: 4, e: 5};
object.filter$(x, v => v % 2 === 0);
// → { b: 2, d: 4 }
```


[filter]: https://github.com/nodef/extra-object/wiki/filter
[filter$]: https://github.com/nodef/extra-object/wiki/filter$
[map]: https://github.com/nodef/extra-object/wiki/map
[reduce]: https://github.com/nodef/extra-object/wiki/reduce
[filterAt]: https://github.com/nodef/extra-object/wiki/filterAt
[reject]: https://github.com/nodef/extra-object/wiki/reject
[rejectAt]: https://github.com/nodef/extra-object/wiki/rejectAt
