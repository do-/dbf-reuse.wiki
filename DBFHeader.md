`DBFHeader` is the object representing the meta information stored at the beginning of a .dbf file.

Instances of this class are accessible in both [DBFReader](DBFReader) and [DBFWriter](DBFWriter) as the `header` field.

# Creation

As `dbf-reuse` never constructs metadata from scratch, it always needs an existing .dbf file to get the header from. So, `DBFHeader` is always produced as a side effect of parsing .dbf by [DBFReader](DBFReader). 

It's made like this: 
* having received the first chunk of data, `DBFReader`:
  * constructs an empty `DBFHeader`;
  * let him cut the necessary portion of the Buffer;
  * goes on with the rest of data;
* `DBFHeader` (the `cut_header` method):
  * determines the header area size (2 byte int at offset 8);
  * stores it as `src` field;
  * reads metadata:
    * including `fields`: the [DBFField](DBFField) collection;
  * returns the original Buffer's slice starting after the header area.

# `getCount` / `setCount`

These two accesor methods operate with the 4 byte integer at offset 4 in the `src` Buffer field. After `setCount`, the `src` is ready to be dumped in a new file, with the newly set number of records.

# `getDate` / `setDate`

This pair works n the same manner with the byte triplet starting at offset 1 in `src`.

`getDate` returns the date read as `YYYY-MM-DD` string.

`setDate` accepts both `YYYY-MM-DD` strings and `Date` objects.

## `_epoch`

Numerous .dbf format specifications unianimously state that the 2nd byte of any .dbf contains the year of its last update minus 1900. 