Find the cubic mean of numbers.

> Similar: [arithmethicMean], [geometricMean], [harmonicMean], [quadriaticMean], [cubicMean].

<br>

```javascript
function cubicMean(...xs)
// xs: a list of numbers
```

<br>

```javascript
const xnumber = require('extra-number');


xnumber.cubicMean(1, 2);
// → 1.6509636244473134  (Math.cbrt(9/2))

xnumber.cubicMean(1, 2, 3);
// → 2.2894284851066637  (Math.cbrt(36/3))

xnumber.cubicMean(1, 2, 3, 4);
// → 2.924017738212866  (Math.cbrt(100/4))
```

<br>
<br>


## References

- [Cubic mean: Wikipedia](https://en.wikipedia.org/wiki/Cubic_mean)


[arithmethicMean]: https://github.com/nodef/extra-math/wiki/arithmethicMean
[cubicMean]: https://github.com/nodef/extra-number/wiki/cubicMean
[geometricMean]: https://github.com/nodef/extra-number/wiki/geometricMean
[harmonicMean]: https://github.com/nodef/extra-number/wiki/harmonicMean
[quadriaticMean]: https://github.com/nodef/extra-number/wiki/quadriaticMean
