Rounds down number to specific precision.

```javascript
number.floor(n, [pre]);
// n:   a number
// pre: to precision (1)
```

```javascript
const number = require('extra-number');

number.floor(9.161);
// 9

number.floor(9.161, 0.01);
// 9.16

number.floor(9.1617, 0.05);
// 9.15
```

### references

- [float: by @mex](https://www.npmjs.com/package/float)
