Find the remainder of x/y with sign of x (truncated division).

> Similar: [rem], [mod], [modp].

<br>

```javascript
function rem(x, y)
// x: dividend
// y: divisor
```

<br>

```javascript
const {rem} = require('extra-number');


rem(1, 10);
// → 1

rem(-1, 10);
// → -1

rem(1, -10);
// → 1
```

<br>
<br>


## References

- [Modulo operation: Wikipedia](https://en.wikipedia.org/wiki/Modulo_operation)


[rem]: https://github.com/nodef/extra-number/wiki/rem
[mod]: https://github.com/nodef/extra-number/wiki/mod
[modp]: https://github.com/nodef/extra-number/wiki/modp
