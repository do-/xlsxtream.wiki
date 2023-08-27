`Workbook` is a class representing common information about an `.xlsx` file.

Once created, it's basically used by application code to access individual [Worksheet](Worksheet)s using `sheetByName` or `sheets` properties.

# Constructor
You don't call it directly. As reading `.xlsx` requires some asynchronous processes (see [load](#load)), instances of this class are created by calling the global `open` function. Its only argument is the path to an `.xlsx` file.

```js
const xlsx = require ('xlsxtream')

const workbook = xlsx.open ('/path/to/book.xlsx')
```
# Properties
## General purpose
| Name   | Description | Notes
| ------ | ----- | -- |
| `sheets` | Array of child [Worksheet](Worksheet) objects | Mostly useful for single sheet books
| `sheetByName` | Index of [Worksheet](Worksheet) objects | 

## For internal use
| Name   | Description | Notes
| ------ | ----- | -- |
| `path` | path to the `.xlsx` file | 
| `sharedStrings` | Array of child shared strings | To decode `t="s"` cells
| `numFmtId` | Array of `numFmtId` values | To decode cells with type derived from style
| `root` | Parsed `xl/workbook.xml` |
| `relationships` | Parsed `xl/_rels/workbook.xml.rels` |
| `zipList`| ZIP TOC | see [zip.list](https://github.com/do-/unzippo)

# Methods
## Runtime
### `getCellValue`
This synchronous method takes an [XMLNode](https://github.com/do-/node-xml-toolkit/wiki/XMLNode) representing a `<c ...>` element and returns the string representing the value of the corresponding cell.

## Loading
### `load`
This top level asynchronous method invokes all other necessary `load... ()`.

### `loadZipList`
This asynchronous method sets the `zipList` property by reading metainformation from the `.xlsx` file.

### `loadRelationships`
This asynchronous method sets the `relationships` property by reading metainformation from the `xl/_rels/workbook.xml.rels` file.

### `loadWorkbook`
This asynchronous method sets the `root` property by reading metainformation from the `xl/workbook.xml` file and then calculates `sheets` and `sheetByName`.

### `loadSharedStrings`
This asynchronous method sets the `sharedStrings` property by reading the shared strings vocabulary.

### `loadSharedStrings`
This asynchronous method sets the `numFmtId` property by reading the `xl/styles.xml` file.