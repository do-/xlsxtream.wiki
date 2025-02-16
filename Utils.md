This helper module exports lightweight functions for scalar data conversion.

# a1ToColIndex
This synchronous function takes the cell reference in [A1 notation](https://learn.microsoft.com/en-us/office/vba/excel/concepts/cells-and-ranges/refer-to-cells-and-ranges-by-using-a1-notation) and returns the corresponding 1 based column number.

```js
const colNum = a1ToColIndex ('AA4') // 27
```

# `toYMD`
This synchronous function takes the string representing the number of days since `1900-01-01` and returns the `YYYY-MM-DD` string representing the corresponding date.

For any NaN argument, `null` is returned.

```js
const dt = toYMD ('42369') // '2015-12-31'
```

# `toHMS`
This synchronous function takes the string representing the fraction of day as a non negative float number less than '1.0' and returns the `HH:MI:SS` string representing the corresponding time.

For any NaN argument, `null` is returned.

```js
const ts = toHMS ('0.99930555555555556') // '23:59:00'
```