Converts a number from one range to another.

```javascript
number.map(n, s0, s1, t0, t1);
// n:  a number
// s0: start of source range
// s1: end of source range
// t0: start of target range
// t1: end of target range
```

```javascript
const number = require('extra-number');

number.map(1, 0, 5, 0, 10);
// 2

number.map(1, 0, 5, 100, 150);
// 110

number.map(1, 0, 5, 100, 200);
// 120
```

### references

- [map-number: by @manferlo81](https://www.npmjs.com/package/map-number)
- [remap-number: by @rogerbf](https://www.npmjs.com/package/remap-number)
- [value-map: by @tooto1985](https://www.npmjs.com/package/value-map)
- [range-map: by @ashleymarkfletcher](https://www.npmjs.com/package/range-map)
- [rate-map: by @shinnn](https://www.npmjs.com/package/rate-map)
- [range-fit: by @bengreenier](https://www.npmjs.com/package/range-fit)
- [map: Arduino](https://www.arduino.cc/reference/en/language/functions/math/map/)
- [map: Processing](https://processing.org/reference/map_.html)
