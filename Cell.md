`Cell` is a class representing a single `<c>` element of a [Row](Row).

# Properties
| Name   | Type | Description | Notes
| ------ | ----- | ----- | --- |
| `formula` | String | The source code for the cell's formula, if any | `undefined` otherwise
| `index` | Number | Logical row number | `rawIndex` parsed with [a1ToColIndex](https://github.com/do-/xlsxtream/wiki/Utils#a1tocolindex)
| `node` | [XMLNode](https://github.com/do-/node-xml-toolkit/wiki/XMLNode) | The source element | 
| `parent` | [Row](Row) | The containing row | 
| `rawIndex` | String | Logical row number source | The `"r"` attribute value

# Methods
## `valueOf ()`
This synchronous no-arguments method overriding the standard [one](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/valueOf) returns a String representing the cell's datum.

Numbers are read from XML as is (so, with `.` as the decimal delimiter, no formatting). Integer numbers happen to be stored in exponential form (e. g. `'1.946003509E9'`), it's up to you to use [parseFloat ()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseFloat), because [parseInt ()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseInt) will return the incorrect value in this case.

Dates are presented in `YYYY-MM-DD` format, time in `HH:MI:SS`. 

No effort is made (nor planned) to properly map scalar values to javaScript objects as the presumed module's purpose is to transform `.xlsx` into [CSV](https://datatracker.ietf.org/doc/html/rfc4180) and other text formats for further bulk load into databases and similar operations.