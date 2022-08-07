Find the cubic mean of numbers.

> Similar: [arithmethicMean], [geometricMean], [harmonicMean], [quadriaticMean], [cubicMean].

<br>

```javascript
function cubicMean(...xs)
// xs: a list of numbers
```

<br>

```javascript
const {cubicMean} = require('extra-number');


cubicMean(1, 2);
// → 1.6509636244473134  (Math.cbrt(9/2))

cubicMean(1, 2, 3);
// → 2.2894284851066637  (Math.cbrt(36/3))

cubicMean(1, 2, 3, 4);
// → 2.924017738212866  (Math.cbrt(100/4))
```

<br>
<br>


## References

- [Cubic mean: Wikipedia](https://en.wikipedia.org/wiki/Cubic_mean)


[cubicMean]: https://github.com/nodef/extra-number/wiki/cubicMean
[geometricMean]: https://github.com/nodef/extra-number/wiki/geometricMean
[harmonicMean]: https://github.com/nodef/extra-number/wiki/harmonicMean
[quadriaticMean]: https://github.com/nodef/extra-number/wiki/quadriaticMean
