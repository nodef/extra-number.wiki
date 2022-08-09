Find the values that appear most often.

> Similar: [mean], [median], [modes], [variance], [range].

<br>

```javascript
function modes(...xs)
// xs: a list of numbers
```

<br>

```javascript
const xnumber = require('extra-number');


xnumber.modes(1, 2);
// → [1, 2]

xnumber.modes(1, 2, 2);
// → [2]

xnumber.modes(1, 2, 2, 3, 3);
// → [2, 3]
```

<br>
<br>


## References

- [Mode (statistics): Wikipedia](https://en.wikipedia.org/wiki/Mode_(statistics))


[mean]: https://github.com/nodef/extra-number/wiki/mean
[median]: https://github.com/nodef/extra-number/wiki/median
[modes]: https://github.com/nodef/extra-number/wiki/modes
[variance]: https://github.com/nodef/extra-number/wiki/variance
[range]: https://github.com/nodef/extra-number/wiki/range
