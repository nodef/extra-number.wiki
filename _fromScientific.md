Converts [scientific notation] to number.

```javascript
fromScientific(txt);
// txt: scientific notation
```

```javascript
const {fromScientific} = require('extra-number');


fromScientific('2.99792458×10⁸');
// → 299792458 (speed of light, in m/s)

fromScientific('1.498*10³');
// → 1498 (speed of sound in air, in m/s)

fromScientific('3.43 X 10 ^ 2');
// → 343 (speed of sound in air, in m/s)
```

[scientific notation]: https://en.wikipedia.org/wiki/Scientific_notation
