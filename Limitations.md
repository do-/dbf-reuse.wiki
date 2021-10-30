Here, are listed basic functional limitations of the `dbf-reuse` library not considered as bugs.

# Common

## Fixed length only

`dbf-reuse` doesn't (yet) support MEMO or other variable length fiels. Maybe it will some day, but this is not at all a priority.

## Tested types are `C`, `N` & `D`

Some other may work or may not. Feel free to file an issue with sample data if you need, say, `L` or another type. With fixed length, it should be easy.

## No file editing

The original purpose of `dbf-reuse` is to import and export .dbf data during ETL procedures. It sees .dbf as Readable or Writable stream, not a direct access file. So it's not suitable for tasks like change one record in a huge .dbf file.

## No indexes

Just for the record: `dbf-reuse` have nothing to do with any kind of dBASE indexes.

# Writing

## Setting number of records at start

In the .dbf file header, at the offset 4, there is a 4 byte integer field representing the total number or records in the file. This is why, when writing the file un stream mode, you must supply this number before any other data.

In ETL scenarios, that means something like exctractind the data first in some buffer table, run a `SELECT COUNT(*)` query and then `SELECT` records from the same buffer.

## No deleted records

Currently, the author have no task to stream writing new .dbf files with some records marked as deleted. This feature may be added later.