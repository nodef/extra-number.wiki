Count the number of significant digits in a number.

<br>

```javascript
function significantDigits(x)
// x: a number
```

<br>

```javascript
const xnumber = require('extra-number');


xnumber.significantDigits(0.0034);
// → 2

xnumber.significantDigits(120.5e50);
// → 4

xnumber.significantDigits(120.5e-50);
// → 4
```

<br>
<br>


## References

- [Significant figures: Wikipedia](https://en.wikipedia.org/wiki/Significant_figures)
- [What is the fastest way to count the number of significant digits of a number?](https://stackoverflow.com/questions/22884720/what-is-the-fastest-way-to-count-the-number-of-significant-digits-of-a-number)
