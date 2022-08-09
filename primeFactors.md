Find the prime factors of a number.

> Similar: [minPrimeFactor], [maxPrimeFactor], [primeFactors].<br>
> Similar: [properDivisors], [primeFactors], [primeExponentials], [isPrime].

<br>

```javascript
function primeFactors(x)
// x: a number
```

<br>

```javascript
const xnumber = require('extra-number');


xnumber.primeFactors(1);
// → []

xnumber.primeFactors(3);
// → [3]

xnumber.primeFactors(21);
// → [3, 7]

xnumber.primeFactors(55);
// → [5, 11]

xnumber.primeFactors(53);
// → [53]
```

<br>
<br>


## References

- [Prime factors of a big number: GeeksforGeeks](https://www.geeksforgeeks.org/prime-factors-big-number/)
- [Prime Factor: Wolfram MathWorld](https://mathworld.wolfram.com/PrimeFactor.html)


[primeFactors]: https://github.com/nodef/extra-number/wiki/primeFactors
[minPrimeFactor]: https://github.com/nodef/extra-number/wiki/minPrimeFactor
[maxPrimeFactor]: https://github.com/nodef/extra-number/wiki/maxPrimeFactor
[primeExponentials]: https://github.com/nodef/extra-number/wiki/primeExponentials
[properDivisors]: https://github.com/nodef/extra-number/wiki/properDivisors
[isPrime]: https://github.com/nodef/extra-number/wiki/isPrime
