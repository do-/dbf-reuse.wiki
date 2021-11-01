# Description

Fist of all, let's point on the article on [Limitations](Limitations). If you find it acceptable, please read on.

DBFWriter is a [Transform Stream](https://nodejs.org/docs/latest/api/stream.html#class-streamtransform) which:
* being created with access to a binary stream representing an existing (template) .dbf file
* and fed with an object mode stream representing new data records
* yields out the binary content of a new .dbf file, 
  * with the same structure as the template provided, 
  * filled up with new data.

# Usage
Making an empty template (zero records .dbf) from an existing file:
```js
const fs = require ('fs')
const {DBFWriter} = require ('dbf-reuse')

let is = fs.createReadStream ('big_old_data.dbf')
let os = fs.createWriteStream ('empty_template.dbf')

await DBFWriter.copyHeader (is, os)
```
Filling it up with data:
```js
const fs          = require ('fs')
const zlib        = require ('zlib')
const {DBFWriter} = require ('dbf-reuse')

let template = fs.createReadStream ('empty_template.dbf')

let source = getRecordsAsReadableObjectStream ()
let count  = getRecordCountAsInt ()

let writer = await DBFWriter.from (tmpl, {
//  encoding            : 'some-antique-dos-encoding',
    count,                             // if not set, remains as copied from the template
//  date                : new Date (), // if not set, remains as copied from the template
//  encoder             : b => b,      // if you supply properly encoded Buffers, not strings, for `C`
//  lowerCaseFieldNames : false        // 0LD $CH00L
})

somehowReportNewFileMetadata ({
  name: 'DATA.DBF',
  size: writer.getFileSize (),         // calculates UNcompressed size
  //... MIME type and so on
})

let destination = getWritableStreamToStoreIt () 

source
  .pipe (writer)
  .pipe (zlib.createGzip ())           // think Content-Encoding: gzip
  .pipe (destination)
```
# Methods
## `DBFWriter.from (template, options)`
Asynchronous static method creating new `DBFWriter` from a given sample.

Parameters:
|Name|Type|Meaning|
|-|-|-|
|`template`| Readable | Stream representing sample DBF file body|
|`options`| Object | bag of options (see below)

Options:
|Name|Type|Meaning|
|-|-|-|
|`encoding`|string|`iconv-lite` compatible name of the character encoding|
|`count`| non negative integer | Number of records in the newly created file|
|`date`|`Date` or `YYYY-MM-DD` String | Date to write in the .dbf header|
|`lowerCaseFieldNames`|`false` or not set | If set to `false`, the case of field names will be left intact|
|`encoder`|any => Buffer | Custom mapper for encoding `C` typed column values|

The `encoding` and `encoder` options are mutually exclusive. Using custom `encoder` seems to be fairly exotic, but may have sense for performance reasons.

Return value: new instance of `DBFWriter`.

## `getFileSize ()`

Return value: planned total `Number` of bytes in .dbf file calculated based on:
* header size;
* record size;
* number of records.

Note: for a `DBFWriter` `w`, any operations on `w.header`, especially calling `w.header.setCount ()`, may alter the result of this method.

# Details
## Creating DBFWriter

First of all, DBFWriter needs to read a template .dbf: to start a new file by copying its header. This is an asynchronous operation, but constructors cannot be `async` in node.js, so instances of this class are obtained with the global `DBFWriter.from` method, not `new` operator.

### Setting `count`

As it's mentioned in [Limitations](Limitations), the .dbf header contains the record counter. So, to maintain data consistency, creating new .dbf file for export, one must provide the number of lines to be written out.

Unless the `count` option is set, that header field value is copied from template.

### Setting `date`

In the same manner, the last modification date is too written in the header. It's much more easy to calculate, but way less important though. 

In any case, it's always better to keep it actual by setting `date`.

## Synopsis
With template header like
```
+------+----------+-----------------
| CODE | DT_FROM  | NAME
+------+----------+-----------------
```
for each incoming javaScript Object
```
{
  code         : 1, 
  __randomJunk :  NaN,
  dt_from      : '1985-01-01', 
  name         : 'Brand New',
  ...
}
```
a line
```
+------+----------+-----------------
|    1 | 19850101 | Brand New
+------+----------+-----------------
```
is written out.

## Field names

Object property names correspond to .dbf field names, read in `ascii` strings, and, by default, transformed toLowerCase.

To disable the latter, use the option
```
 lowerCaseFieldNames: false,
```

Properties with names not corresponding to any field are silently ignored.

## `null` and other special values

JavaScript `null`s and `undefined` (including non existing fields) are written as sequences of space characters (0x20).

## `C`haracter data

Non-null javaScript values corresponding to `C` typed fields are first converted `toString ()` and `trim ()`med.

The obtained `string` value is mapped to `Buffer`. If `encoding` is set, this is done by `iconv-lite`. Otherwise, custom `encoder` function may be used. If neither is provided, `Buffer.from (..., 'ascii')` is used.

If the Buffer obtained exceeds the field length, the stream is destroyed with an error "Data too long for column '...'".

Shorter values are right padded with spaces (0x20).

## `N`umbers

NB: Not yet implemented

### Integer

For each .dbf field of type `N` with 0 decimal digits the corresponding javaScript value is converted to integer Number:
* Boolean `true` and `false` are mapped to `1` and `0` respectively;
* all other are subject to `parseInt`.

The resulting `NaN`s are treated as `null`s (see above). Numbers are converted to String, then to Buffer in `ascii` encoding.

If the Buffer obtained is too long, the stream is destroyed with an error "Data too long for column '...'".

Otherwise, it's written left padded with spaces (0x20).

### Fractional

For each .dbf field of type `N` with at least one decimal digit the corresponding javaScript value is subject to `parseFloat`.

The resulting `NaN`s are treated as `null`s (see above). Numbers are converted to String with `toPrecision()`, then to Buffer in `ascii` encoding.

If the Buffer obtained is too long, the stream is destroyed with an error "Data too long for column '...'".

Otherwise, it's written left padded with spaces (0x20).

## `D`ates

For each .dbf field of type `D` the corresponding javaScript value is converted to `YYYYMMDD` String:
* from `YYYY-MM-DD...` Strings, first 10 characters are taken, `-`s are deleted;
* for `Date` objects, `getFullYear()`, `1+getMonth()` and `getDate()` are concatenated;
* for integer numbers (as milliseconds since the Epoch), `Date` objects are constructed, then converted as described above.

If the Buffer obtained is too long, the stream is destroyed with an error "Invalid data for column '...'".

The `YYYYMMDD` String is `ascii` translated to Buffer and then written to its exactly 8 bytes.