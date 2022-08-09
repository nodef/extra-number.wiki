Re-map a number from one range to another.

> Similar: [constrain], [normalize], [remap], [lerp].

<br>

```javascript
function remap(x, r, R, t, T)
// x: a number
// r: lower bound of current range
// R: upper bound of current range
// t: lower bound of target range
// T: upper bound of target range
```

<br>

```javascript
const xnumber = require('extra-number');


xnumber.remap(25, 0, 100, 0, 1366);
// → 341.5

xnumber.remap(110, 0, 100, -20, -10);
// → -9
```

<br>
<br>


## References

- [map(): Processing reference](https://processing.org/reference/map_.html)
- [map-number package by Manolin](https://www.npmjs.com/package/map-number)
- [remap-number package by Roger Berg Falk](https://www.npmjs.com/package/remap-number)
- [value-map package by Tommy](https://www.npmjs.com/package/value-map)
- [range-map package by Ashley Fletcher](https://www.npmjs.com/package/range-map)
- [rate-map package by @shinnn](https://www.npmjs.com/package/rate-map)
- [range-fit package by Ben Greenier](https://www.npmjs.com/package/range-fit)
- [map(): Arduino reference](https://www.arduino.cc/reference/en/language/functions/math/map/)
- [map(): Processing  reference](https://processing.org/reference/map_.html)


[remap]: https://github.com/nodef/extra-number/wiki/remap
[constrain]: https://github.com/nodef/extra-number/wiki/constrain
[normalize]: https://github.com/nodef/extra-number/wiki/normalize
[lerp]: https://github.com/nodef/extra-number/wiki/lerp
