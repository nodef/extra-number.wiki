Converts [roman numerals] to number.

```javascript
number.fromRoman(txt);
// txt: roman numerals
```

```javascript
const number = require('extra-number');

number.fromRoman('DCXLIX');
// 649

number.fromRoman('CMXXVIII');
// 928

number.fromRoman('- x c i x');
// -99
```

[roman numerals]: https://en.wikipedia.org/wiki/Roman_numerals
