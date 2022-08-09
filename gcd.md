Find the greatest common divisor of numbers.

> Similar: [gcd], [lcm].

<br>

```javascript
function gcd(...xs)
// xs: a list of numbers
```

<br>

```javascript
const xnumber = require('extra-number');


xnumber.gcd(6, 15);
// → 3

xnumber.gcd(6, 15, 21);
// → 3

xnumber.gcd(6, 15, 20);
// → 1
```

<br>
<br>


## References

- [Fastest way to compute the greatest common divisor](https://lemire.me/blog/2013/12/26/fastest-way-to-compute-the-greatest-common-divisor/)
- [Euclidean algorithm: Wikipedia](https://en.wikipedia.org/wiki/Euclidean_algorithm)


[gcd]: https://github.com/nodef/extra-number/wiki/gcd
[lcm]: https://github.com/nodef/extra-number/wiki/lcm
