Starting this project, the author was developing a node.js based application and needed a library to implement data import/export with a legacy dBASE III+ format. Mostly for generating .dbf files looking just like old ones, but filled with actual data.

He scanned through the npm registry and have found some modules coping with .dbf (the most advanced of them being [dbffile](https://github.com/yortus/DBFFile)), but:
* they all required access to the file system;
* none of then provided a streaming API.

So he decided to first create from scratch a minimalistic library:
* doing nothing but converting javaScript objects to .dbf records and vice versa
  * as Transformer streams, for easy piping
* using existing .dbf files as source for metadata.