Converts number in words to number.

```javascript
number.fromWords(txt);
// txt: number in words
```

```javascript
const number = require('extra-number');

number.fromWords('twelve');
// 12

number.fromWords('thirteen thousand three');
// 13003

number.fromWords('forty two point eight nine');
// 42.89
```
