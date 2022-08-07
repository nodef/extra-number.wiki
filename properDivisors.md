List all divisors of a number, except itself.

> Similar: [properDivisors], [aliquotSum], [isPrime].

<br>

```javascript
function properDivisors(x)
// x: a number
```

<br>

```javascript
const {properDivisors} = require('extra-number');


properDivisors(6);
// → [1, 2, 3]

properDivisors(1);
// → []

properDivisors(0);
// → []

properDivisors(-24);
// → [1, 2, 3, 4, 6, 8, 12]
```

<br>
<br>


## References

- [Proper Divisor: Wolfram Mathworld](http://mathworld.wolfram.com/ProperDivisor.html)


[properDivisors]: https://github.com/nodef/extra-number/wiki/properDivisors
[aliquotSum]: https://github.com/nodef/extra-number/wiki/aliquotSum
[isPrime]: https://github.com/nodef/extra-number/wiki/isPrime
