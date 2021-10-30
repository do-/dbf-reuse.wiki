# Basic usage

```
const iconv = require ('iconv-lite') // or whatever iconv you use
const {DBFReader} = require ('dbf-reuse')

let reader = new DBFReader ({
//  decoder             : b => iconv.decode (b, 'some-antique-dos-encoding'),
//  deletedFieldName    : '_deleted',   // if you need deleted records
//  lowerCaseFieldNames : false         // 0ld $c00l
})

let src = // ... .dbf file body as binary Readable Stream
let dst = // ... object mode Writable Stream to store parsed content

src.pipe (reader).pipe (dst)

```
