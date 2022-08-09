Find the remainder of x/y with sign of y (floored division).

> Similar: [rem], [mod], [modp].

<br>

```javascript
function mod(x, y)
// x: dividend
// y: divisor
```

<br>

```javascript
const xnumber = require('extra-number');


xnumber.mod(1, 10);
// → 1

xnumber.mod(-1, 10);
// → 9

xnumber.mod(1, -10);
// → -9
```

<br>
<br>


## References

- [Modulo operation: Wikipedia](https://en.wikipedia.org/wiki/Modulo_operation)


[rem]: https://github.com/nodef/extra-number/wiki/rem
[mod]: https://github.com/nodef/extra-number/wiki/mod
[modp]: https://github.com/nodef/extra-number/wiki/modp
