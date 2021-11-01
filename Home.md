This is the wiki documentation about `dbf-reuse`: a node.js library providing streaming API for working with .dbf files.
# About
First of all, we do apologize for some explicit [Limitations](Limitations).

Maybe you would check the  [Motivation](Motivation) behind this project.
# For users
To **read** data from an existing .dbf file, use [DBFReader](DBFReader).

To **copy** a given .dbf file sructure and then **fill** it with new data, use [DBFWriter](DBFWriter).
# For developers
To better understand technical details, you may read about [DBFHeader](DBFHeader) and [DBFField](DBFField).

# References

* DBF format descriptions:
  * something called [dBASE Version 7](http://www.dbase.com/Knowledgebase/INT/db7_file_fmt.htm)
  * by commercial [DBF Viewer 2000](https://www.dbf2002.com/dbf-file-format.html)  
  * most pretty [HTML](http://www.independent-software.com/dbase-dbf-dbt-file-format.html) version by fellow Mozambique web masters
* [SO answer](https://stackoverflow.com/questions/52590941/how-to-interpret-the-language-driver-name-in-a-dbase-dbf-file#52957718) about code pages