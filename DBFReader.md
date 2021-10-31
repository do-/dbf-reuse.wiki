# Description

DBFReader is a [Transform Stream](https://nodejs.org/docs/latest/api/stream.html#class-streamtransform) which:
* being fed with a binary stream representing a .dbf file body
* yields out its parsed content as a stream of plain javaScript objects.

# Usage
```js
const iconv = require ('iconv-lite') // or whatever iconv you use
const {DBFReader} = require ('dbf-reuse')

let reader = new DBFReader ({
//  nulls               : true          // if you want explicit null values
//  decoder             : b => iconv.decode (b, 'some-antique-dos-encoding'),
//  deletedFieldName    : '_deleted',   // if you need deleted records
//  lowerCaseFieldNames : false         // 0ld $c00l
})

let src = // ... .dbf file body as binary Readable Stream
let dst = // ... object mode Writable Stream to store parsed content

src.pipe (reader).pipe (dst)

```
# Options
|Name|Meaning|
|-|-|
|`nulls`|`true` if it is necessary to add explicit `null` values for empty fields instead of skipping it|
|`decoder`|A Buffer to String mapper for decoding `C` typed column values|
|`deletedFieldName`|If set, deleted records will have such field with `true` value|
|`lowerCaseFieldNames`|If set to `false`, the case of field names will be left intact|
# Details
Fist of all, let's point on the article on [Limitations](Limitations). If you find it acceptable, please read on.
## Synopsys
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

Each byte sequence representing a `C` field value (in form of Buffer) is mapped to String with the supplied `decoder` function. For example:
```
decoder: b => iconv.decode (b, 'some-antique-dos-encoding'),
```
`dbf-reuse` doesn't rely on any specific recode library to avoid adding excessive dependencies.

Without an explicitly set `decoder`, the `ascii` encoding is used.

Right padding space charcters are trimmed out.

## `N`umbers

Every number is read from .dbf in form of javaStcript __`String`__, never `Number`. This is to avoid floating point rounding errors and similar problems.

Left padding space charcters are trimmed out.

## `D`ates

For .dbf `D` type, too, the javaStcript `String` type is used. For dates without time part, the javaScript `Date` class could cause some problems with timezone shifts.

Date values are presented in the form of `YYYY-MM-DD` strings, compatible with XML and most SQL implementations.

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