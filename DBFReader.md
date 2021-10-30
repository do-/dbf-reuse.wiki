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
# Description

DBFReader is a [Transform Stream](https://nodejs.org/docs/latest/api/stream.html#class-streamtransform) which:
* being fed with a binary stream representing a .dbf file body
* yields out its parsed content as a stream of plain javaScript objects.