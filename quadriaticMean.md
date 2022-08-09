Find the quadriatic mean of numbers.

> Similar: [arithmethicMean], [geometricMean], [harmonicMean], [quadriaticMean], [cubicMean].

<br>

```javascript
function quadriaticMean(...xs)
// xs: a list of numbers
```

<br>

```javascript
const xnumber = require('extra-number');


xnumber.quadriaticMean(1, 2);
// → 1.5811388300841898  (Math.sqrt(5/2))

xnumber.quadriaticMean(1, 2, 3);
// → 2.160246899469287  (Math.sqrt(14/3))

xnumber.quadriaticMean(1, 2, 3, 4);
// → 2.7386127875258306  (Math.sqrt(30/4))
```

<br>
<br>


## References

- [Root mean square: Wikipedia](https://en.wikipedia.org/wiki/Root_mean_square)


[arithmethicMean]: https://github.com/nodef/extra-math/wiki/arithmethicMean
[quadriaticMean]: https://github.com/nodef/extra-number/wiki/quadriaticMean
[geometricMean]: https://github.com/nodef/extra-number/wiki/geometricMean
[harmonicMean]: https://github.com/nodef/extra-number/wiki/harmonicMean
[cubicMean]: https://github.com/nodef/extra-number/wiki/cubicMean
