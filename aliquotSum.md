Gives sum of all [proper divisors] of n (see [aliquot sum]).

```javascript
number.aliquotSum(n);
// n: a number
```

```javascript
const number = require('extra-number');

number.aliquotSum(6);
// 6 (1+2+3)

number.aliquotSum(1);
// 0

number.aliquotSum(0);
// 0

number.aliquotSum(-24);
// 36 (1+2+3+4+6+8+12)
```

[proper divisors]: http://mathworld.wolfram.com/ProperDivisor.html
[aliquot sum]: https://en.wikipedia.org/wiki/Aliquot_sum
