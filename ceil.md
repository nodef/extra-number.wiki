Round up a number to specific precision.

> Similar: [floor], [ceil], [round].

<br>

```javascript
function ceil(x, pre)
// x:   a number
// pre: to precision [1]
```

<br>

```javascript
const xnumber = require('extra-number');


xnumber.ceil(9.121, 1);
// → 10

xnumber.ceil(9.121, 0.01);
// → 9.13

xnumber.ceil(9.1217, 0.05);
// → 9.15
```

<br>
<br>


## References

- [float package by Michael Storgaard](https://www.npmjs.com/package/float)


[floor]: https://github.com/nodef/extra-number/wiki/floor
[ceil]: https://github.com/nodef/extra-number/wiki/ceil
[round]: https://github.com/nodef/extra-number/wiki/round
