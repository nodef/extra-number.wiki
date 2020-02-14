Converts number to [scientific notation].

```javascript
number.toScientific(n);
// n: a number
```

```javascript
const number = require('extra-number');

number.toScientific(695700000);
// '6.957×10⁸' (radius of Sun in m)

number.toScientific(3390000);
// '3.3899999999999997×10⁶' (radius of Earth in m)

number.toScientific(0.000000000053);
// '5.3×10⁻¹¹' (radius of Hydrogen atom)
```

[scientific notation]: https://en.wikipedia.org/wiki/Scientific_notation
