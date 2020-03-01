Rounds number to specific precision.
> Also helps to deal with [number precision problems].

```javascript
number.round(n, [pre]);
// n:   a number
// pre: to precision (1e-12)
```

```javascript
const number = require('extra-number');

/* 1. round to specific precision */
number.round(9.135, 1);
// 9

number.round(9.135, 1e-2);
// 9.14

number.round(9.1357, 0.05);
// 9.15

 
/* 2. round precision errors */
0.1*0.2
// 0.020000000000000004

number.round(0.1*0.2);
// 0.02
```

### references

- [How to deal with floating point number precision in JavaScript?](https://stackoverflow.com/questions/1458633/how-to-deal-with-floating-point-number-precision-in-javascript)
- [fixfloat: by @dragonwong](https://www.npmjs.com/package/fixfloat)
- [float: by @mex](https://www.npmjs.com/package/float)

[number precision problems]: https://stackoverflow.com/questions/1458633/how-to-deal-with-floating-point-number-precision-in-javascript
