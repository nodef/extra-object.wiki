Check if an object is empty.

> Similar: [size], [isEmpty].

<br>

```javascript
function isEmpty(x)
// x: an object
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3};
object.isEmpty(x);
// → false

var x = {};
object.isEmpty(x);
// → true
```

<br>
<br>


## References

- [Data.List.null: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:null)
- [List.isEmpty: elm](https://package.elm-lang.org/packages/elm/core/latest/List#isEmpty)
- [Array.length: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/length)
- [Array.isEmpty: sugarjs](https://sugarjs.com/docs/#/Array/isEmpty)


[size]: https://github.com/nodef/extra-object/wiki/size
[isEmpty]: https://github.com/nodef/extra-object/wiki/isEmpty
