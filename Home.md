`xlsxtream` is a module for reading tabulated data from `.xlsx` (and, in general, [OOXML](https://en.wikipedia.org/wiki/Office_Open_XML)) workbooks using node.js [streams API](https://nodejs.org/dist/latest/docs/api/stream.html). 

# Installation
```
npm install xlsxtream
```
# Usage
```js
const xlsx = require ('xlsxtream')

const wb = await xlsx.open ('/path/to/book.xlsx')

const ws = wb.sheetByName.Sheet1
// const ws = workbook.sheets [0] // WARNING: physical order

// just measuring 
const lastRow = await ws.getLastRow ()
if (lastRow.index > 10000) throw Error ('Size limit exceeded')

// extracting text, easy
const stringArrays = await ws.getObjectStream ()
for await (const [A, B, C] of stringArrays) {
  console.log (`A=${A}, B=${B}, C=${C}`)
  console.log (` (read ${worksheet.position} of ${worksheet.size} bytes)`)
}

// advanced processing
const rows = await ws.getRowStream ()
for await (const row of rows) {
  console.log (`Logical #${row.index}, physical #${row.num}`)
  for (const cell of cells) {
    if (cell === null) {
      // empty cell, missing from XML
    }
    else {
      // process cell.index, cell.valueOf () etc.
    }
  }
}
```
# Rationale
Though [`exceljs`](https://github.com/exceljs/exceljs) is the standard _de facto_ for working with `.xlsx` files in the node.js ecosystem, it appears to be ab it too resource greedy for some applications.