Join entries together into a string.

> Similar: [concat], [join].

<br>

```javascript
function join(x, sep, asc)
// x:   an object
// sep: separator [,]
// asc: associator [=]
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3};
object.join(x);
// → 'a=1,b=2,c=3'

object.join(x, ', ', ' => ');
// → 'a => 1, b => 2, c => 3'
```

<br>
<br>


## References

- [Array.prototype.join: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)
[concat]: https://github.com/nodef/extra-object/wiki/concat
[join]: https://github.com/nodef/extra-object/wiki/join
