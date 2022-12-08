List all key-value pairs.

> Similar: [entries], [hasEntry], [randomEntry].<br>
> Similar: [keys], [values], [entries].

<br>

```javascript
function entries(x)
// x: an object
```

```javascript
const object = require('extra-object');

var x = {a: 1, b: 2, c: 3};
object.entries(x);
// → [ [ 'a', 1 ], [ 'b', 2 ], [ 'c', 3 ] ]
```

<br>
<br>


## References

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)


[keys]: https://github.com/nodef/extra-object/wiki/keys
[values]: https://github.com/nodef/extra-object/wiki/values
[entries]: https://github.com/nodef/extra-object/wiki/entries
[hasEntry]: https://github.com/nodef/extra-object/wiki/hasEntry
[randomEntry]: https://github.com/nodef/extra-object/wiki/randomEntry
