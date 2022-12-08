Check if value is an object.

```javascript
function is(v)
// v: a value
```

```javascript
const object = require('extra-object');

object.is({a: 1, b: 2});
// → true

object.is({});
// → true

object.is(1);
// → false
```

<br>
<br>


## References

- [Array.isArray: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray)
- [Array.isArray: sugarjs](https://sugarjs.com/docs/#/ES5/Array/isArray)
