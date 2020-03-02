Limits a number within given range.

```javascript
number.clamp(n, t0, t1);
// n:  a number
// t0: start of target range
// t1: end of target range
```

```javascript
const number = require('extra-number');

number.clamp(1.6, 2, 6);
// 2

number.clamp(2.6, 2, 6);
// 2.6

number.clamp(7.6, 2, 6);
// 6
```

### references

- [clamp: by @hughsk](https://www.npmjs.com/package/clamp)
- [clamp: DirectX HLSL](https://docs.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-clamp)
- [clamp: OpenGL SL](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/clamp.xhtml)
- [clamp: R language](https://www.rdocumentation.org/packages/raster/versions/3.0-12/topics/clamp)
- [std.algorithm.comparison.clamp: D language](https://dlang.org/library/std/algorithm/comparison/clamp.html)
- [Mathf.Clamp: Unity](https://docs.unity3d.com/ScriptReference/Mathf.Clamp.html)
- [Math.Clamp: .NET](https://docs.microsoft.com/en-us/dotnet/api/system.math.clamp?view=netcore-3.1)
- [std::clamp: C++ reference](https://en.cppreference.com/w/cpp/algorithm/clamp)
- [Clamping (graphics): Wikipedia](https://en.wikipedia.org/wiki/Clamping_(graphics))
