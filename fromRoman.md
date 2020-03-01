Converts [roman numerals] to number.

```javascript
number.fromRoman(txt);
// txt: roman numerals
```

```javascript
const number = require('extra-number');

number.fromRoman('IX');
// 9

number.fromRoman('CMXXVIII');
// 928

number.fromRoman('- x c i x');
// -99

number.fromRoman('IIII');
// 4 (additive notation)

number.fromRoman('XXIIII');
// 24 (additive notation)
```

[roman numerals]: https://en.wikipedia.org/wiki/Roman_numerals
