Check if value is a number.

<br>

```javascript
function is(v)
// v: a value
```

<br>

```javascript
const xnumber = require('extra-number');


xnumber.is(3.14);
// → true

xnumber.is(NaN);
// → true (an unexpressable number)

xnumber.is('3.14');
// → false

xnumber.is({'value': 3.14});
// → false

xnumber.is(null);
// → false
```

<br>
<br>


## References

- [Number: MDN Web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)
