Find keys with a given value.

> Similar: [searchValue], [searchValueAll].<br>
> Similar: [find], [search], [searchValue].

<br>

```javascript
function searchValueAll(x, v, fc, fm)
// x:  an object
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: -2, c: 3, d: 2, e: 5};
object.searchValueAll(x, 2);
// → [ 'd'                    ^

object.searchValueAll(x, 2, (a, b) => Math.abs(a) - Math.abs(b));
// → [ 'b', 'd' ] ^           ^

object.searchValueAll(x, 2, null, v => Math.abs(v));
// → [ 'b', 'd' ] ^           ^
```

<br>
<br>


## References

- [List-Extra.elemIndices: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndices)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)


[searchValue]: https://github.com/nodef/extra-object/wiki/searchValue
[searchValueAll]: https://github.com/nodef/extra-object/wiki/searchValueAll
[search]: https://github.com/nodef/extra-object/wiki/search
[find]: https://github.com/nodef/extra-object/wiki/find
