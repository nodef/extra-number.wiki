Find the remainder of x/y with +ve sign (euclidean division).

> Similar: [rem], [mod], [modp].

<br>

```javascript
function modp(x, y)
// x: dividend
// y: divisor
```

<br>

```javascript
const xnumber = require('extra-number');


xnumber.modp(1, 10);
// → 1

xnumber.modp(-1, 10);
// → 9

xnumber.modp(1, -10);
// → 1
```

<br>
<br>


## References

- [Modulo operation: Wikipedia](https://en.wikipedia.org/wiki/Modulo_operation)


[rem]: https://github.com/nodef/extra-number/wiki/rem
[mod]: https://github.com/nodef/extra-number/wiki/mod
[modp]: https://github.com/nodef/extra-number/wiki/modp
