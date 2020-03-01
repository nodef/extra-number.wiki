Rounds up number to specific precision.

```javascript
number.ceil(n, [pre]);
// n:   a number
// pre: to precision (1)
```

```javascript
const number = require('extra-number');

number.ceil(9.121);
// 10

number.ceil(9.121, 0.01);
// 9.13

number.ceil(9.1217, 0.05);
// 9.15
```

### references

- [float: by @mex](https://www.npmjs.com/package/float)
