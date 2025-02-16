`Row` is a class representing a single `<row>` element of a [Worksheet](Worksheet).

# Properties
| Name   | Type | Description | Notes
| ------ | ----- | ----- | --- |
| `cells` | ...[Cell](Cell) | Cells iterator | Skipped cells represented by `null`s
| `index` | Number | Logical row number | Parsed `rawIndex`
| `node` | [XMLNode](https://github.com/do-/node-xml-toolkit/wiki/XMLNode) | The source element | 
| `num` | Number | Physical row number | Counted while parsing, may be less than `index` |
| `parent` | [Worksheet](Worksheet) | The containing worksheet | 
| `rawIndex` | String | Logical row number source | The `"r"` attribute value

# Methods
## toArrayOfStrings ()
This synchronous no-arguments method returns an Array of Strings representing values of all cells in this `Row`. 

The array length is determined by the logical index (the `"r"` attribute) of the last `<c>` child element. Skipped cells (missing from XML) are shown as zero length strings (`''`).

All other strings are generated with [Cell.valueOf ()](https://github.com/do-/xlsxtream/wiki/Cell#valueof-).

This method is used internally by `Worksheet.getObjectStream ()`.

```js
const [A, B, C] = myRow.toArrayOfStrings ()
console.log (`A=${A}, B=${B}, C=${C}`)
```