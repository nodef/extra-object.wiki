Find all keys of entries passing a test.

> Similar: [search], [searchAll].<br>
> Similar: [find], [search], [searchValue].

<br>

```javascript
function searchAll(x, ft)
// x:  an object
// ft: test function (v, k, x)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: -2};
object.searchAll(x, v => v === 2);
// → [ 'b' ]     ^

object.searchAll(x, v => Math.abs(v) === 2);
// → [ 'b', 'd' ]
```

<br>
<br>


## References

- [List-Extra.elemIndices: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndices)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)


[search]: https://github.com/nodef/extra-object/wiki/search
[searchAll]: https://github.com/nodef/extra-object/wiki/searchAll
[searchValue]: https://github.com/nodef/extra-object/wiki/searchValue
[find]: https://github.com/nodef/extra-object/wiki/find
