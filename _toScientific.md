Converts number to [scientific notation].

```javascript
toScientific(n);
// n: a number
```

```javascript
const {toScientific} = require('extra-number');


toScientific(695700000);
// → '6.957×10⁸' (radius of Sun in m)

toScientific(3390000);
// → '3.3899999999999997×10⁶' (radius of Earth in m)

toScientific(0.000000000053);
// → '5.3×10⁻¹¹' (radius of Hydrogen atom)
```

[scientific notation]: https://en.wikipedia.org/wiki/Scientific_notation
