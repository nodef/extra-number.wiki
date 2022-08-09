Find the number of ways to put n objects in m bins (n=sum(kᵢ)).

> Similar: [factorial], [binomial], [multinomial].

<br>

```javascript
function multinomial(...ks)
// ks: objects per bin (kᵢ)
```

<br>

```javascript
const xnumber = require('extra-number');


xnumber.multinomial(1, 2);
// → 3

xnumber.multinomial(1, 2, 3);
// → 60

xnumber.multinomial(1, 2, 3, 4);
// → 12600
```

<br>
<br>


## References

- [Multinomial distribution: Wikipedia](https://en.wikipedia.org/wiki/Multinomial_distribution)


[binomial]: https://github.com/nodef/extra-number/wiki/binomial
[multinomial]: https://github.com/nodef/extra-number/wiki/multinomial
[factorial]: https://github.com/nodef/extra-number/wiki/factorial
