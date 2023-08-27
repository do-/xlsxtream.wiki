`Workbook` is a class representing common information about an `.xlsx` file.

# Constructor
You don't call it directly. As reading `.xlsx` requires some asynchronous processes, instances of this class are created by calling the global `open` function. Its only argument is the path to an `.xlsx` file.

```js
const xlsx = require ('xlsxtream')

const workbook = xlsx.open ('/path/to/book.xlsx')
```
# Properties
| Name   | Description | Notes
| ------ | ----- | -- |
| `path` | path to the `.xlsx` file | 
| `sheets` | Array of child [Worksheet](Worksheet) objects | Mostly useful for single sheet books
| `sheetByName` | Index of [Worksheet](Worksheet) objects | 
| `sharedStrings` | Array of child shared strings | To decode `t="s"` cells
| `numFmtId` | Array of `numFmtId` values | To decode cells with type derived from style
