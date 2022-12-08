Find values of entries passing a test.

> Similar: [find], [findAll].<br>
> Similar: [find], [search].

<br>

```javascript
function findAll(x, ft)
// x:  an object
// ft: test function (v, k, x)
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3, d: 4};
object.findAll(x, v => v % 2 === 0);
// → [ 2, 4 ]       ^           ^

object.findAll(x, v => v % 8 === 0);
// → []
```

<br>
<br>


## References

- [Data.List.find: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:find)
- [List-Extra.find: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#find)
- [Array.find: sugarjs](https://sugarjs.com/docs/#/Array/find)


[find]: https://github.com/nodef/extra-object/wiki/find
[findAll]: https://github.com/nodef/extra-object/wiki/findAll
[search]: https://github.com/nodef/extra-object/wiki/search
[searchValue]: https://github.com/nodef/extra-object/wiki/searchValue
