Sum all proper divisors of a number.

> Similar: [properDivisors], [aliquotSum], [isPrime].

<br>

```javascript
function aliquotSum(x)
// x: a number
```

<br>

```javascript
const {aliquotSum} = require('extra-number');


aliquotSum(6);
// → 6 (1+2+3)

aliquotSum(1);
// → 0

aliquotSum(0);
// → 0

aliquotSum(-24);
// → 36 (1+2+3+4+6+8+12)
```

<br>
<br>


## References

- [Proper Divisor: Wolfram Mathworld](https://mathworld.wolfram.com/ProperDivisor.html)
- [Aliquot sum: Wikipedia](https://en.wikipedia.org/wiki/Aliquot_sum)


[properDivisors]: https://github.com/nodef/extra-number/wiki/properDivisors
[aliquotSum]: https://github.com/nodef/extra-number/wiki/aliquotSum
[isPrime]: https://github.com/nodef/extra-number/wiki/isPrime
