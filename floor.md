Round down a number to specific precision.

> Similar: [floor], [ceil], [round].

<br>

```javascript
function floor(x, pre)
// x:   a number
// pre: to precision (1)
```

<br>

```javascript
const xnumber = require('extra-number');


xnumber.floor(9.161, 1);
// → 9

xnumber.floor(9.161, 0.01);
// → 9.16

xnumber.floor(9.1617, 0.05);
// → 9.15
```

<br>
<br>


## References

- [float package by Michael Storgaard](https://www.npmjs.com/package/float)


[floor]: https://github.com/nodef/extra-number/wiki/floor
[ceil]: https://github.com/nodef/extra-number/wiki/ceil
[round]: https://github.com/nodef/extra-number/wiki/round
