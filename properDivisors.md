List all divisors of a number, except itself.

> Similar: [properDivisors], [aliquotSum].<br>
> Similar: [properDivisors], [primeFactors], [primeExponentials], [isPrime].

<br>

```javascript
function properDivisors(x)
// x: a number
```

<br>

```javascript
const xnumber = require('extra-number');


xnumber.properDivisors(6);
// → [1, 2, 3]

xnumber.properDivisors(1);
// → []

xnumber.properDivisors(0);
// → []

xnumber.properDivisors(-24);
// → [1, 2, 3, 4, 6, 8, 12]
```

<br>
<br>


## References

- [Proper Divisor: Wolfram Mathworld](http://mathworld.wolfram.com/ProperDivisor.html)


[properDivisors]: https://github.com/nodef/extra-number/wiki/properDivisors
[aliquotSum]: https://github.com/nodef/extra-number/wiki/aliquotSum
[isPrime]: https://github.com/nodef/extra-number/wiki/isPrime
[primeFactors]: https://github.com/nodef/extra-number/wiki/primeFactors
[primeExponentials]: https://github.com/nodef/extra-number/wiki/primeExponentials
