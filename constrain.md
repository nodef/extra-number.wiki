Constrain a number within a minimum and a maximum value.

> Similar: [constrain], [normalize], [remap], [lerp].

<br>

```javascript
function constrain(x, min, max)
// x:   a number
// min: minimum value
// max: maximum value
```

<br>

```javascript
const xnumber = require('extra-number');


xnumber.constrain(20, 0, 50);
// → 20

xnumber.constrain(-10, 0, 100);
// → 0

xnumber.constrain(120, 0, 100);
// → 100
```

<br>
<br>


## References

- [constrain(): Processing reference](https://processing.org/reference/constrain_.html)
- [clamp package by Hugh Kennedy](https://www.npmjs.com/package/clamp)
- [std::clamp: cppreference](https://en.cppreference.com/w/cpp/algorithm/clamp)
- [std.algorithm.comparison.clamp: D-lang documentation](https://dlang.org/library/std/algorithm/comparison/clamp.html)
- [clamp(): raster package by R documentation](https://www.rdocumentation.org/packages/raster/versions/3.0-12/topics/clamp)
- [Math.Clamp: .NET docs](https://docs.microsoft.com/en-us/dotnet/api/system.math.clamp?view=netcore-3.1)
- [clamp: Direct3D HLSL](https://docs.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-clamp)
- [clamp: OpenGL Reference pages](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/clamp.xhtml)
- [Mathf.Clamp: Unity documentation](https://docs.unity3d.com/ScriptReference/Mathf.Clamp.html)
- [Clamping (graphics): Wikipedia](https://en.wikipedia.org/wiki/Clamping_(graphics))


[constrain]: https://github.com/nodef/extra-number/wiki/constrain
[normalize]: https://github.com/nodef/extra-number/wiki/normalize
[remap]: https://github.com/nodef/extra-number/wiki/remap
[lerp]: https://github.com/nodef/extra-number/wiki/lerp
