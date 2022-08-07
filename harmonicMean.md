Find the harmonic mean of numbers.

> Similar: [arithmethicMean], [geometricMean], [harmonicMean], [quadriaticMean], [cubicMean].

<br>

```javascript
function harmonicMean(...xs)
// xs: a list of numbers
```

<br>

```javascript
const {harmonicMean} = require('extra-number');


harmonicMean(1, 2);
// → 1.3333333333333333  (4/3)

harmonicMean(1, 2, 3);
// → 1.6363636363636365  (18/11)

harmonicMean(1, 2, 3, 4);
// → 1.92  (48/25)
```

<br>
<br>


## References

- [Harmonic mean: Wikipedia](https://en.wikipedia.org/wiki/Harmonic_mean)


[harmonicMean]: https://github.com/nodef/extra-number/wiki/harmonicMean
[geometricMean]: https://github.com/nodef/extra-number/wiki/geometricMean
[quadriaticMean]: https://github.com/nodef/extra-number/wiki/quadriaticMean
[cubicMean]: https://github.com/nodef/extra-number/wiki/cubicMean
