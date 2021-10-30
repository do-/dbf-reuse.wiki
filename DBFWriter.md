# Disclaimer

This page describes the software not yet developed. Actually, this is the requirements description.

# Usage

```
const iconv = require ('iconv-lite') // just copy/pasted it
const {DBFWriter} = require ('dbf-reuse')

let xmp = // ... sample .dbf file body as binary Readable Stream

let writer = await DBFWriter.from (xmp, {
//  count               : ...,         // if not set, remains copied from the template
//  date                : new Date (), // if not set, remains copied from the template
//  encoder             : s => iconv.encode (s, 'some-antique-dos-encoding'),
//  lowerCaseFieldNames : false        // 0ld $c00l
})

let src = // ... object mode Readable Stream with data records to be written out
let dst = // ...  Writable Stream to save the .dbf file body

src.pipe (writer).pipe (dst)
```
