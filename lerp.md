Gives a number based on weight, within given range.

```javascript
number.lerp(s0, s1, w);
// s0: start of range
// s1: end of range
// w:  weight (0->1)
```

```javascript
const number = require('extra-number');

number.lerp(2, 6, 0.2);
// 2.8

number.lerp(2, 6, 0.5);
// 4

number.lerp(2, 6, 0.8);
// 5.2
```

### references

- [lerp: Processing](https://processing.org/reference/lerp_.html)
- [std::lerp: C++ reference](https://en.cppreference.com/w/cpp/numeric/lerp)
- [lerp: by @mattdesl](https://www.npmjs.com/package/lerp)
- [Mathf.Lerp: Unity](https://docs.unity3d.com/ScriptReference/Mathf.Lerp.html)
- [lerp: DirectX HLSL](https://docs.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-lerp)
- [lerp: CG toolkit](https://developer.download.nvidia.com/cg/lerp.html)
- [Linear interpolation: Wikipedia](https://en.wikipedia.org/wiki/Linear_interpolation)
