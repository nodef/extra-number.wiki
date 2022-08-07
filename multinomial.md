Find the number of ways to put n objects in m bins (n=sum(kᵢ)).

> Similar: [factorial], [binomial], [multinomial].

<br>

```javascript
function multinomial(...ks)
// ks: objects per bin (kᵢ)
```

<br>

```javascript
const {multinomial} = require('extra-number');


multinomial(1, 2);
// → 3

multinomial(1, 2, 3);
// → 60

multinomial(1, 2, 3, 4);
// → 12600
```

<br>
<br>


## References

- [Multinomial distribution: Wikipedia](https://en.wikipedia.org/wiki/Multinomial_distribution)


[binomial]: https://github.com/nodef/extra-number/wiki/binomial
[multinomial]: https://github.com/nodef/extra-number/wiki/multinomial
[factorial]: https://github.com/nodef/extra-number/wiki/factorial
