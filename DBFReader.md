# Description

DBFReader is a [Transform Stream](https://nodejs.org/docs/latest/api/stream.html#class-streamtransform) which:
* being fed with a binary stream representing a .dbf file body
* yields out its parsed content as a stream of plain javaScript objects.

# Usage
```js
const {DBFReader} = require ('dbf-reuse')

let reader = new DBFReader ({
//  encoding            : 'some-antique-dos-encoding'
//  decoder             : b => b,       // why not reading C as raw Buffers?
//  deletedFieldName    : '_deleted',   // if you need deleted records
//  lowerCaseFieldNames : false         // 0ld $ch00l
})

let src = // ... .dbf file body as binary Readable Stream
let dst = // ... object mode Writable Stream to store parsed content

src.pipe (reader).pipe (dst)

```
# Options
|Name|Type|Description|Note
|-|-|-|-|
|`nulls`| `true` or nor set | if `true`, `null` values are added | by default, they are skipped
|`encoding`| `string` | `iconv-lite` compatible name of the character encoding | use it only if the .dbf header is misleading
|`decoder`| Buffer => string | A mapper function for decoding `C` typed column values||
|`deletedFieldName`|`string`| If set, deleted records will have such field with `true` value | By default, not set; deleted records are skipped
|`lowerCaseFieldNames`|`false` or not set | If `false`, the case of field names will be left intact | By default, names are converted toLowerCase
|`no_data`|`true` or not set | If `true`, only the header is parsed, then the stream is destroyed | For internal use

The `encoding` and `decoder` options are mutually exclusive. Using custom `decoder` seems to be fairly exotic, but may have sense for performance reasons.

# Details
Fist of all, let's point on the article on [Limitations](Limitations). If you find it acceptable, please read on.
## Synopsis
For each table row like
```
+------+---+----------+-----------------
| CODE | N | DT_FROM  | NAME
+------+---+----------+-----------------
|    1 |   | 19850101 | Brand New
...
```
you get a plain javaScript Object
```
{
   code    : '1', 
// n       :  null,        // with `nulls` option only
   dt_from : '1985-01-01', 
   name    : 'Brand New',
   ...
}
```
## Field names

Object property names correspond to .dbf field names, read in `ascii` strings, and, by default, transformed toLowerCase.

To disable the latter, use the option
```
 lowerCaseFieldNames: false,
```

## `null` values

Sequences of only spaces (0x20) are mapped to javaScript `null`s.

This is, too, the case for the `C` type, so zero length strings are never emitted by DBFReader, in an Oracle like manner.

Unless the `nulls` option is set on, `null`s aren't added to resulting objects at all.

## `C`haracter data

Each byte sequence representing a `C` field value (in form of Buffer) is mapped with some `decoder` function.

By default, it's the `iconv-lite` decoder for the code page calculated from the "language driver ID" (29th header byte) - so, normally, there is no need to set encoding manually.

There may be, however, broken files with misleading IDs: for that case, the `encoding` option is available.

Finally, one may opt to use some custom `decoder` function. Its output may not be a string at all. For example: with
```
decoder: b => b,
```
raw Buffers will appear in resulting objects instead of strings. That may have sense to avoid extra operations if the parsed content is to be written to some stream with the same encoding as the source .dbf.

Without `encoding` nor `decoder` explicitly set and with unknown language ID, as a last resort, `Buffer.toString ('ascii')` is used.

Right padding space characters are trimmed out of any output string.

## `N`umbers

Every number is read from .dbf in form of javaStcript __`String`__, never `Number`. This is to avoid floating point rounding errors and similar problems.

Left padding space characters are trimmed out.

## `D`ates

For .dbf `D` type, too, the javaStcript `String` type is used. For dates without time part, the javaScript `Date` class could cause some problems with timezone shifts.

Date values are presented in `YYYY-MM-DD` format, as per [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601), compatible with 
* [XML](https://www.w3.org/TR/xmlschema11-2/#date) and 
* [SQL-92](http://www.contrib.andrew.cmu.edu/~shadow/sql/sql1992.txt) (look up p. 91 for "date value").

## Deleted records

By default, records marked as deleted are skipped. To obtain them in the output, one can create DBFReader with the option `deletedFieldName`:

```
  deletedFieldName: '_deleted', // or any other name
```

In this case, deleted records will appear with the corresponding mark:

```
  {_deleted: true, ...
```

The value here is javaScript Boolean `true`. For normal, actual records, the mark isn't added, so explicit `false` values never happen here.