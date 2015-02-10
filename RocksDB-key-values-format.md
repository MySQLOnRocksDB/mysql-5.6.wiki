Since RocksDB is a key-value storage, the MySQL structured information has to be encoded in plain key-value form. All data on the instance is stored in a single RocksDB database in flat key-value space. Tables can be distributed between multiple column families. Each table consists of a primary key and potentially a set of secondary keys. Each key has its own unique ID. Let's take a look at an example table and how it is stored in RocksDB:

    create table t1 (
      a varchar(50) primary key,
      b integer,
      c varchar(75),
      d varchar(100),
      key(c),
      unique(d)
    )

## Primary key
    key: index number, M(a)
    value: NULL-bitmap,b,c,d

Primary key stores all data in the table. They key consists of 4 bytes index number followed by the memcmpomarable format if the primary key. Memcomparable format allows ordering of values by using memcmp "c" function. This is much more efficient than writing a custom comparator. The value for the primary key stores the remainder of non-key columns. We do not store key in there since we already store it as a part of a key. However, if any information was lost during conversion to the memcomparable form, we store the restore information there.

## Non-unique index (c)
    key: index number,NULL-bitmap, M(c), M(a)
    value: empty or restore data

For non-unique index, we store memcomparable forms of both index and primary key as a part of a key. Value either empty or contains restore data if needed

## Unique index (d)
    key: index number,NULL-bitmap, M(d)
    value: M(a), restore data

Unique index stores only the index column as a part of a key. The primary key column is stored as a part of a value.

## Memcomparable format
It is important to be able to compare keys without de-serializing, ie writing custom comparator. It is possible to represent MySQL data in memcomparable way.

For simple, fixed width data types, the type itself is memcomparable. For varchar data type, things become tricker. The most obvious solution is to pad the varchar data type to its maximum length. This wastes lots of space. We implemented a different approach. Briefly, we store data in groups of 8 and have a length marker every 8 bytes. We're going to move to a different schema though. The idea is to use null-terminators. Since '\0' is less than any other character, this works. However, the problem is that varchars can have '\0' inside. We encode '\0' as ('\0', 0x255) and encode the end of the string as ('\0', '\0').

To implement different encodings, we have to convert strings to some basic format. For instance for latin encoding, all we have to do is to convert all characters to the uppercase. This way, memcmp will effctively ignore case. To restore the original data, all we have to do is to store a bitmask which says which characters were converted to uppercase. This is a restore data. For more complex collations, things are more trickier. We might choose to use just the original string as restore data.