Find the least prime number which divides a number.

> Similar: [minPrimeFactor], [maxPrimeFactor], [primeFactors].

<br>

```javascript
function minPrimeFactor(x)
// x: a number
```

<br>

```javascript
const xnumber = require('extra-number');


xnumber.minPrimeFactor(1);
// → 0

xnumber.minPrimeFactor(3);
// → 3

xnumber.minPrimeFactor(21);
// → 3

xnumber.minPrimeFactor(55);
// → 5

xnumber.minPrimeFactor(53);
// → 53
```

<br>
<br>


## References

- [Least Prime Factor: Wolfram MathWorld](https://mathworld.wolfram.com/LeastPrimeFactor.html)


[minPrimeFactor]: https://github.com/nodef/extra-number/wiki/minPrimeFactor
[maxPrimeFactor]: https://github.com/nodef/extra-number/wiki/maxPrimeFactor
[primeFactors]: https://github.com/nodef/extra-number/wiki/primeFactors
