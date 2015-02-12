Since RocksDB is a key-value storage, the MySQL structured information has to be encoded in plain key-value form. All data in a single instance is stored in one RocksDB database in flat key-value space. Tables can be distributed between multiple column families. Each table consists of a primary key and, potentially, a set of secondary keys. Each index has its own unique ID. Let's take a look at an example table and how it is stored in RocksDB:

    create table t1 (
      a varchar(50) primary key,
      b integer,
      c varchar(75),
      d varchar(100),
      key(c),
      unique(d),
      unique(c,d),
    )

## Primary key
    key: index number, M(a)
    value: NULL-bitmap,b,c,d

Primary key stores all data in the table. They key consists of 4 bytes index number followed by the memcomparable format of the primary key. Memcomparable format allows comparison of two values by using simple memcmp "c" function. This is much more efficient than parsing out individual fields from the key and doing type-specific comparisons. 

The value for the primary key stores the remainder of non-key columns. In most cases, we do not store key columns in there since we already store them as a part of a key. However, if any information was lost during conversion to the memcomparable form, we store the restore information or actual key column value in there.

## Non-unique index (c)
    key: index number,NULL-byte, M(c), M(a)
    value: empty or restore data

For non-unique index, we store memcomparable forms of both index and primary key as a part of a key. Similar to the primary index, the key starts with 4 bytes index number. Then memcomparable forms of secondary and primary keys follow. If the secondary key nullable, it is prepended by one byte flag. The flag value of 0 means that the field is NULL. In this case, M(c) is empty. The primary key can't be NULL, therefore there is no flag. 

The key for the primary index doesn't have NULL-byte since primary keys can't be NULLable.

The value for the secondary index is either empty or contains restore data/original key column value(s) if needed

## Unique index (d)
    key: index number,NULL-byte, M(d)
    value: M(a), restore data

Unique index stores only index column(s) as a part of a key. Primary key column(s) are stored as a part of the value.

## Multi column-index index (c,d)
    key: index number,NULL-byte,M(c),NULL-byte,M(d)
    value: M(a), restore data
Multi-column indexes are encoded by concatenating memcomparable representations of their constituents one after another. All nullable columns are preceded by NULL bytes. Multi column primary keys also concatenate memcomparable forms one after another. No NULL bytes are needed for primary keys.

## Memcomparable format
It is important to be able to compare keys without de-serializing and doing type-specific comparisons. It is possible to represent MySQL data in memcomparable way. There is a number of subtle details to get things right, including: multi-column keys, case-insensitive collations, even more complex collations, multi columns records with variable length columns.

For simple, fixed width data types, we use MySQL-provided facilities. For details, see Field_xxx::make_sort_key method in MySQL code. For integral types it adjusts the sign bit and reverses little endian byte order. For varchar data type, things become tricker. The most obvious solution is to pad the varchar data type to its maximum length. This wastes lots of space. We implemented a different approach. Briefly, we store data in groups of 8 and have a length marker every 8 bytes. We're going to move to a different schema though. The idea is to use null-terminators. Since '\0' is less than any other character, this works. However, the problem is that varchars can have '\0' inside. We encode '\0' as ('\0', 0x255) and encode the end of the string as ('\0', '\0').

To implement different encodings, we have to convert strings to some basic format. For instance for latin encoding, all we have to do is to convert all characters to the uppercase. This way, memcmp will effectively ignore case. To restore the original data, all we have to do is to store a bitmask which says which characters were converted to uppercase. This is a restore data. For more complex collations, things are more trickier. We might choose to use just the original string as restore data. Note that as of present time, the restore data is not implemented. We just store the original varchar data.

There are two types of memcmp which we do in RocksDB storage engine: regular and reverse. By default, we use direct comparator which is effectively the same as memcmp. However, if the column family name starts with "rev:", we'll be using reverse comparator (return -memcmp(a,b)); It makes it more efficient to iterate ranges in reverse. RocksDB uses prefix compression inside blocks of SST files. This somewhat slows reverse iterator. By reversing the order, we make reverse iteration faster (for instance, on queries such as select * from t1 desc limit 100;)