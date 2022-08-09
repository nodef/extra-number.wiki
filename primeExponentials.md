Find the prime factors and respective exponents of a number.

> Similar: [properDivisors], [primeFactors], [primeExponentials], [isPrime].

<br>

```javascript
function primeExponentials(x)
// x: a number
```

<br>

```javascript
const xnumber = require('extra-number');


xnumber.primeExponentials(1);
// → []

xnumber.primeExponentials(9);
// → [[3, 2]]

xnumber.primeExponentials(63);
// → [[3, 2], [7, 1]]

xnumber.primeExponentials(605);
// → [[5, 1], [11, 2]]

xnumber.primeExponentials(53);
// → [[53, 1]]
```

<br>
<br>


## References

- [Prime factors of a big number: GeeksforGeeks](https://www.geeksforgeeks.org/prime-factors-big-number/)
- [FactorInteger: Wolfram Language & System Documentation Center](https://reference.wolfram.com/language/ref/FactorInteger.html)
- [Prime Factorization: Wolfram MathWorld](https://mathworld.wolfram.com/PrimeFactorization.html)
- [Prime Factor: Wolfram MathWorld](https://mathworld.wolfram.com/PrimeFactor.html)


[primeExponentials]: https://github.com/nodef/extra-number/wiki/primeExponentials
[minPrimeFactor]: https://github.com/nodef/extra-number/wiki/minPrimeFactor
[maxPrimeFactor]: https://github.com/nodef/extra-number/wiki/maxPrimeFactor
[primeFactors]: https://github.com/nodef/extra-number/wiki/primeFactors
[properDivisors]: https://github.com/nodef/extra-number/wiki/properDivisors
[isPrime]: https://github.com/nodef/extra-number/wiki/isPrime
