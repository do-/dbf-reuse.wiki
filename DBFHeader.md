This page is part of developer, not user documentation. To operate on .dbf files use [DBFReader](DBFReader) or [DBFWriter](DBFWriter).

`DBFHeader` is the object representing the meta information stored at the beginning of a .dbf file.

Instances of this class are accessible in both [DBFReader](DBFReader) and [DBFWriter](DBFWriter) as the `header` field.

# Creation

As `dbf-reuse` never constructs metadata from scratch, it always needs an existing .dbf file to get the header from. So, `DBFHeader` is always produced as a side effect of parsing .dbf by [DBFReader](DBFReader).

It's made like this: 
* having received the first chunk of data, `DBFReader`:
  * constructs an empty `DBFHeader`;
  * let him cut the necessary portion of the Buffer;
  * goes on with the rest of data;
    * unless the `no_data` option is set.
* `DBFHeader` (the `cut_header` method):
  * determines the header area size (2 byte int at offset 8);
  * stores it as `src` field;
  * reads metadata:
    * including `fields`: the [DBFField](DBFField) collection;
  * returns the original Buffer's slice starting after the header area.

To construct a standalone `DBFHeader` instance, a temporary `DBFReader` is created with the `no_data` option. This is what `DBFHeader.from` method does.

# Properties
|Name|Type|Description|Note|
|-|-|-|-|
|`_ver`|Number|.dbf format version number|8bit int at offset 0|
|`len`|Number|.dbf header size, in bytes|16bit int at offset 8|
|`src`|Buffer|.dbf header raw source|`src.length == len`|
|`_step`|Number|.dbf record size, in bytes|16bit int at offset 10|
|`fields`|Array of [DBFField](DBFField)|Field descriptors||
|`_epoch`|Number|1900 or 2000|see below|
|`_lang`|Number|language driver ID ([oddly](https://stackoverflow.com/questions/52590941/how-to-interpret-the-language-driver-name-in-a-dbase-dbf-file#52957718) enumerated code page)|8bit int at offset 29|

# Methods

## `getCount` / `setCount`

These two accessor methods operate with the 4 byte integer at offset 4 in the `src` Buffer field. After `setCount`, the `src` is ready to be dumped in a new file, with the newly set number of records.

`setCount` is called when [DBFWriter](DBFWriter).from is called with the `count` option set.

`getCount` is used by `getFileSize` (see below).

## `getDate` / `setDate`

This pair works in the same manner with the byte triplet starting at offset 1 in `src`.

`getDate` returns the date read as `YYYY-MM-DD` string.

`setDate` accepts both `YYYY-MM-DD` strings and `Date` objects. It is used when [DBFWriter](DBFWriter).from is called with the `date` option set.

## About `_epoch`

Numerous .dbf format specifications unianimously state that the 2nd byte of any .dbf means the year (AD) of its last update minus 1900. The first file found in the wild (and included here as a test sample) starts with `03 0F`, as if dBASE III+ was in use in 1915. For sure, this is 2015, just some rogue dbase implementation shifted the time scale.

To cope with year numbers,  `DBFHeader` contains the `_epoch` field. Normally it's 1900, but if the 2nd byte is less than 83 (the year of first .dbf ever used), it's changed to 2000.

## `getFileSize`

Knowing:
* the header size `h`,
* the record size `r`,
* the number of records `n` (see `getCount`) --

it's trivial to calculate the (yet unwritten) file's total size as `h + r * n + 1` (the trailing +1 if for the end of file `0xA` byte).

This method is exposed for application code as [DBFWriter](DBFWriter)'s `getFileSize`, 

It can be used to set the `Content-Length` HTTP header, especially with `Content-Encoding: gzip`, when the whole file can be never materialized locally.