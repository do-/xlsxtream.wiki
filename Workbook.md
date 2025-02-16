`Workbook` is a class representing common information about an `.xlsx` file.

Once created, it's basically used by application code to access individual [Worksheet](Worksheet)s using `sheetByName` or `sheets` properties.

# Constructor
You don't call it directly. As reading `.xlsx` requires some asynchronous processes (see [load](#load)), instances of this class are created by calling the global `open` function. Its only argument is the path to an `.xlsx` file.

```js
const xlsx = require ('xlsxtream')

const workbook = await xlsx.open ('/path/to/book.xlsx')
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
| `numFmtId` | Array of `numFmtId` values | To decode cells with type derived from style
| `path` | path to the `.xlsx` file | 
| `sharedStrings` | Array of [shared strings](https://learn.microsoft.com/en-us/office/open-xml/spreadsheet/working-with-the-shared-string-table?tabs=cs) | To decode `t="s"` cells
| `sheetId2Name` | the Map of internal IDs to visible sheet names | 
| `zipList`| ZIP TOC | see `entries`, [`node-stream-zip`](https://www.npmjs.com/package/node-stream-zip)

# Methods
None of these is to ever be called directly. `await xlsx.open (fileName)` instead

### `load`
This top level asynchronous method invokes all other necessary `load... ()`.

### `loadRelationships`
This asynchronous method sets the `relationships` property by reading metainformation from the `xl/_rels/workbook.xml.rels` file and launches other methods based on the information found.

### `loadSharedStrings`
This asynchronous method sets the `sharedStrings` property by reading the shared strings vocabulary.

### `loadStyles`
This asynchronous method sets the `numFmtId` property by reading the `xl/styles.xml` file.

### `loadWorkbook`
This asynchronous method sets the `sheetId2Name` property by reading metainformation from the `xl/workbook.xml` file.

### `loadZipList`
This asynchronous method sets the `zipList` property by reading metainformation from the `.xlsx` file.
