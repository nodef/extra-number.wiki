Converts [roman numerals] to number.

```javascript
fromRoman(txt);
// txt: roman numerals
```

```javascript
const {fromRoman} = require('extra-number');


fromRoman('IX');
// → 9

fromRoman('CMXXVIII');
// → 928

fromRoman('- x c i x');
// → -99

fromRoman('IIII');
// → 4 (additive notation)

fromRoman('XXIIII');
// → 24 (additive notation)
```

[roman numerals]: https://en.wikipedia.org/wiki/Roman_numerals
