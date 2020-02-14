Checks if value is [number].

```javascript
number.is(x);
// x: a value
```

```javascript
const number = require('extra-number');

number.is(3.14);
// true

number.is(NaN);
// true (an unexpressable number)

number.is('3.14');
// false

number.is({'value': 3.14});
// false

number.is(null);
// false
```

[number]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number
