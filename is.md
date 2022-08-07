Check if value is a number.

<br>

```javascript
function is(v)
// v: a value
```

<br>

```javascript
const {is} = require('extra-number');


is(3.14);
// → true

is(NaN);
// → true (an unexpressable number)

is('3.14');
// → false

is({'value': 3.14});
// → false

is(null);
// → false
```

<br>
<br>


## References

- [Number: MDN Web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)
