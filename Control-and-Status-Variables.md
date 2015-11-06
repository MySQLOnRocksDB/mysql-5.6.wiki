## Configuration
rocksdb_strict_collation_exceptions=regex1,regex2,...   - list of patterns of table names which are allowed to have indexes on columns with non-binary collations.

## Command variables
Setting these is a command to do something:

``@@rocksdb_force_flush_memtable_now`` - flush the memtable (for default CF?)

## Status variables

###  Writes to SST tables
These are global counters that count the total number of entries (like key/value pairs of tombstones) that were put into SST files.

* rocksdb_num_sst_entry_put
* rocksdb_num_sst_entry_delete
* rocksdb_num_sst_entry_singledelete
* rocksdb_num_sst_entry_merge
* rocksdb_num_sst_entry_other
