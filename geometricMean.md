Find the geometric mean of numbers.

> Similar: [arithmethicMean], [geometricMean], [harmonicMean], [quadriaticMean], [cubicMean].

<br>

```javascript
function geometricMean(...xs)
// xs: a list of numbers
```

<br>

```javascript
const xnumber = require('extra-number');


xnumber.geometricMean(1, 2);
// → 1.4142135623730951  (Math.sqrt(2))

xnumber.geometricMean(1, 2, 3);
// → 1.8171205928321397  (Math.cbrt(6))

xnumber.geometricMean(1, 2, 3, 4);
// → 2.2133638394006434  (Math.pow(24, 1/4))
```

<br>
<br>


## References

- [Geometric mean: Wikipedia](https://en.wikipedia.org/wiki/Geometric_mean)


[arithmethicMean]: https://github.com/nodef/extra-math/wiki/arithmethicMean
[geometricMean]: https://github.com/nodef/extra-number/wiki/geometricMean
[harmonicMean]: https://github.com/nodef/extra-number/wiki/harmonicMean
[quadriaticMean]: https://github.com/nodef/extra-number/wiki/quadriaticMean
[cubicMean]: https://github.com/nodef/extra-number/wiki/cubicMean
