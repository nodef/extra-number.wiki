Round a number to specific precision.

> Similar: [floor], [ceil], [round].

<br>

```javascript
function round(x, pre)
// x:   a number
// pre: to precision [1]
```

<br>

```javascript
const xnumber = require('extra-number');


xnumber.round(9.135, 1);
// → 9

xnumber.round(9.135, 1e-2);
// → 9.14

xnumber.round(9.1357, 0.05);
// → 9.15

0.1 + 0.2
// → 0.30000000000000004 (why?)

xnumber.round(0.1 + 0.2, 1e-12);
// → 0.3 (nice!)
```

<br>
<br>


## References

- [How to deal with floating point number precision in JavaScript?](https://stackoverflow.com/questions/1458633/how-to-deal-with-floating-point-number-precision-in-javascript)
- [fixfloat package by @dragonwong](https://www.npmjs.com/package/fixfloat)
- [float package by Michael Storgaard](https://www.npmjs.com/package/float)


[floor]: https://github.com/nodef/extra-number/wiki/floor
[ceil]: https://github.com/nodef/extra-number/wiki/ceil
[round]: https://github.com/nodef/extra-number/wiki/round
