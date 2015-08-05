 MyRocks manages several internal information such as mappings between index id and column family id. MyRocks stores all data dictionary entries in a dedicated RocksDB column family named `__system__`. We call it System Column Family (System CF). System CF is separated from column families used by applications. For debugging purposes, MyRocks provides information_schema tables printing data dictionary entries.

 Currently MyRocks has the following data dictionary data models.

1. Table Name => internal index id mappings

  key: RDBSE_KEYDEF::DDL_ENTRY_INDEX_START_NUMBER(0x1) + dbname.tablename

  value: version + {index_id}*n_indexes_of_the_table

  This dictionary is updated when index definition is updated -- adding/dropping a table/index.
  Version is internal data dictionary version (currently hard coded as 0x1) and uses 2 bytes. Dictionary id and index_id are 4 bytes.
  Index id is assigned when creating a new index. Index id is sequentially incremented and never reused across different indexes. This means you can not create more than 2^32 indexes within the same MyRocks instance in total.

2. Internal index id => CF id

  key: RDBSE_KEYDEF::INDEX_CF_MAPPING(0x2) + index_id

  value: version, cf_id

  A row is inserted when a new index is created. When dropping an index, matched row is removed.
  cf_id is 4 bytes.

3. CF id => CF flags

  key: RDBSE_KEYDEF::CF_DEFINITION(0x3) + cf_id

  value: version, {is_reverse_cf, is_auto_cf}

  A row is inserted when new column family is created. When dropping a column family, matched row is removed. cf_flags is 4 bytes in total. Currently only two bits are used.

4. Binlog entry (updated at commit)

  key: RDBSE_KEYDEF::BINLOG_INFO_INDEX_NUMBER (0x4)

  value: version, {binlog_name,binlog_pos,binlog_gtid}

  This dictionary entry is at most one record, and updated at transaction commit (binlog commit).
  If binary log was disabled, this entry was not updated.
  Binlog name and binlog gtid are two byte length encoded, and not null terminated. Binlog pos is 4 bytes.

5. Ongoing drop index entry

  key: RDBSE_KEYDEF::DDL_DROP_INDEX_ONGOING(0x5) + index_id

  value: version

  This data dictionary entry was introduced to support "Fast drop/truncate table" feature in MyRocks. When dropping a table (indexes), MyRocks adds target indexes into this data dictionary then a client gets reply very quickly -- without waiting for completing drop table. MyRocks background schedules a compaction filter, periodically checking rows, and if all of rows associated with the index were removed, it deletes the index id from this data dictionary.

6. index stats

  key: RDBSE_KEYDEF::INDEX_STATISTICS(0x6) + index_id

  value: version, {materialized PropertiesCollector::IndexStats}

  This data dictionary is added/updated/deleted if index statistics need to be changed.

7. Current maximum index id

  key: RDBSE_KEYDEF::CURRENT_MAX_INDEX_ID(0x7)

  value: version, current max index id

  This data dictionary is updated when creating a new index.


Data dictionary operations are atomic inside RocksDB. For example, when creating a table with two indexes, it is necessary to call Put three times, and MyRocks does it with single WriteBatch.
