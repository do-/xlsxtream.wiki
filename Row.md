`Row` is a class representing a single `<row>` element of a [Worksheet](Worksheet).

# Properties
| Name   | Type | Description | Notes
| ------ | ----- | ----- | --- |
| `parent` | [Worksheet](Worksheet) | The containing worksheet | 
| `node` | [XMLNode](https://github.com/do-/node-xml-toolkit/wiki/XMLNode) | The source element | 
| `num` | Number | Physical row number | Counted while parsing |
| `rawIndex` | String | The logical row number | The `"r"` attribute value
| `index` | Number | The logical row number | Parsed `rawIndex`
