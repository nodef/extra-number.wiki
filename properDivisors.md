Gives a list of numbers that n is divisible by, except itself (see [proper divisors]).

```javascript
number.properDivisors(n);
// n: a number
// --> [proper divisor/factor...]
```

```javascript
const number = require('extra-number');

number.properDivisors(6);
// [1, 2, 3]

number.properDivisors(1);
// [1]

number.properDivisors(0);
// []

number.properDivisors(-24);
// [1, 2, 3, 4, 6, 8, 12]
```

[proper divisors]: http://mathworld.wolfram.com/ProperDivisor.html
