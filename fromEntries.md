Convert entries to object.

> Similar: [fromEntries], [fromLists].

<br>

```javascript
function fromEntries(x)
// x: entries
```

```javascript
const object = require('extra-object');

var es = [['a', 1], ['b', 2], ['c', 3]];
object.fromEntries(es);
// → { a: 1, b: 2, c: 3 }
```

<br>
<br>


## References

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)


[fromEntries]: https://github.com/nodef/extra-object/wiki/fromEntries
[fromLists]: https://github.com/nodef/extra-object/wiki/fromLists
