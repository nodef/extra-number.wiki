Converts number in words to number.

```javascript
fromWords(txt);
// txt: number in words
```

```javascript
const {fromWords} = require('extra-number');


fromWords('twelve');
// → 12

fromWords('thirteen thousand three');
// → 13003

fromWords('forty two point eight nine');
// → 42.89
```
