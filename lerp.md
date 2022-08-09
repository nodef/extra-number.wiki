Linearly interpolate a number between two numbers.

> Similar: [constrain], [normalize], [remap], [lerp].

<br>

```javascript
function lerp(x, y, t)
// x: start number
// y: stop number
// t: interpolant ∈ [0, 1]
```

<br>

```javascript
const xnumber = require('extra-number');


xnumber.lerp(80, 320, 0.8);
// → 272

xnumber.lerp(80, 320, 0.20);
// → 128

xnumber.lerp(80, 320, 0.32);
// → 156.8
```

<br>
<br>


## References

- [lerp(): Processing reference](https://processing.org/reference/lerp_.html)
- [Vector3.Lerp: Unity documentation](https://docs.unity3d.com/ScriptReference/Vector3.Lerp.html)


[lerp]: https://github.com/nodef/extra-number/wiki/lerp
[constrain]: https://github.com/nodef/extra-number/wiki/constrain
[normalize]: https://github.com/nodef/extra-number/wiki/normalize
[remap]: https://github.com/nodef/extra-number/wiki/remap
