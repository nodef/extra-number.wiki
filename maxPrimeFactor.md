Find the greatest prime number which divides a number.

> Similar: [minPrimeFactor], [maxPrimeFactor], [primeFactors].

<br>

```javascript
function maxPrimeFactor(x)
// x: a number
```

<br>

```javascript
const xnumber = require('extra-number');


xnumber.maxPrimeFactor(1);
// → 0

xnumber.maxPrimeFactor(3);
// → 3

xnumber.maxPrimeFactor(21);
// → 7

xnumber.maxPrimeFactor(55);
// → 11

xnumber.maxPrimeFactor(53);
// → 53
```

<br>
<br>


## References

- [Greatest Prime Factor: Wolfram MathWorld](https://mathworld.wolfram.com/GreatestPrimeFactor.html)
- [Find largest prime factor of a number: GeeksforGeeks](https://www.geeksforgeeks.org/find-largest-prime-factor-number/)


[maxPrimeFactor]: https://github.com/nodef/extra-number/wiki/maxPrimeFactor
[minPrimeFactor]: https://github.com/nodef/extra-number/wiki/minPrimeFactor
[primeFactors]: https://github.com/nodef/extra-number/wiki/primeFactors
