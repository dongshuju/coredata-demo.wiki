#### 1. Creat `CoreData.SQLite` file
Create `CoreData.SQLite` file if not exist.

#### 2. connect to sqlite data base file
```
CoreData: annotation: Core Data multi-threading assertions enabled.
CoreData: annotation: Connecting to sqlite database file at "/Users/dongshuju/Library/Developer/CoreSimulator/Devices/D3B19B70-9FFB-4DCF-9B56-3065EF80EEA0/data/Containers/Data/Application/B5C1789B-05F8-4A30-95E0-2DD8D114B9D4/Library/Application Support/CoreDataStack.sqlite"
```

#### 3. creating schema.
```
CoreData: sql: BEGIN EXCLUSIVE
CoreData: sql: SELECT TBL_NAME FROM SQLITE_MASTER WHERE TBL_NAME = 'Z_METADATA'
CoreData: sql: CREATE TABLE ZBOOK ( Z_PK INTEGER PRIMARY KEY, Z_ENT INTEGER, Z_OPT INTEGER, ZPUBLICDATE TIMESTAMP, ZBOOKNAME VARCHAR, ZCATEGORY VARCHAR ) 
CoreData: sql: CREATE TABLE ZREADER ( Z_PK INTEGER PRIMARY KEY, Z_ENT INTEGER, Z_OPT INTEGER, ZAGE INTEGER, ZNAME VARCHAR ) 
```

#### 4.0 Creating primary key table.
```
CoreData: sql: CREATE TABLE Z_PRIMARYKEY (Z_ENT INTEGER PRIMARY KEY, Z_NAME VARCHAR, Z_SUPER INTEGER, Z_MAX INTEGER)
CoreData: sql: INSERT INTO Z_PRIMARYKEY(Z_ENT, Z_NAME, Z_SUPER, Z_MAX) VALUES(1, 'Book', 0, 0)
CoreData: sql: INSERT INTO Z_PRIMARYKEY(Z_ENT, Z_NAME, Z_SUPER, Z_MAX) VALUES(2, 'Reader', 0, 0)
CoreData: sql: CREATE TABLE Z_METADATA (Z_VERSION INTEGER PRIMARY KEY, Z_UUID VARCHAR(255), Z_PLIST BLOB)
CoreData: sql: SELECT TBL_NAME FROM SQLITE_MASTER WHERE TBL_NAME = 'Z_METADATA'
CoreData: sql: DELETE FROM Z_METADATA WHERE Z_VERSION = ?
CoreData: sql: INSERT INTO Z_METADATA (Z_VERSION, Z_UUID, Z_PLIST) VALUES (?, ?, ?)
CoreData: sql: SELECT TBL_NAME FROM SQLITE_MASTER WHERE TBL_NAME = 'Z_MODELCACHE'
CoreData: sql: CREATE TABLE Z_MODELCACHE (Z_CONTENT BLOB)
CoreData: sql: INSERT INTO Z_MODELCACHE (Z_CONTENT) VALUES (?)
```

#### 5.0 Insert New data to SQLite table
Here Insert into `ZREADER` Table which is storage Reader Entity in `CoreData.xcdatamodeld`.
Below SQL insert ten Book NSManagedModel into ZREADER.
```
CoreData: sql: COMMIT
CoreData: sql: BEGIN EXCLUSIVE
CoreData: sql: INSERT INTO ZREADER(Z_PK, Z_ENT, Z_OPT, ZAGE, ZNAME) VALUES(?, ?, ?, ?, ?)
CoreData: sql: INSERT INTO ZREADER(Z_PK, Z_ENT, Z_OPT, ZAGE, ZNAME) VALUES(?, ?, ?, ?, ?)
CoreData: sql: INSERT INTO ZREADER(Z_PK, Z_ENT, Z_OPT, ZAGE, ZNAME) VALUES(?, ?, ?, ?, ?)
CoreData: sql: INSERT INTO ZREADER(Z_PK, Z_ENT, Z_OPT, ZAGE, ZNAME) VALUES(?, ?, ?, ?, ?)
CoreData: sql: INSERT INTO ZREADER(Z_PK, Z_ENT, Z_OPT, ZAGE, ZNAME) VALUES(?, ?, ?, ?, ?)
CoreData: sql: INSERT INTO ZREADER(Z_PK, Z_ENT, Z_OPT, ZAGE, ZNAME) VALUES(?, ?, ?, ?, ?)
CoreData: sql: INSERT INTO ZREADER(Z_PK, Z_ENT, Z_OPT, ZAGE, ZNAME) VALUES(?, ?, ?, ?, ?)
CoreData: sql: INSERT INTO ZREADER(Z_PK, Z_ENT, Z_OPT, ZAGE, ZNAME) VALUES(?, ?, ?, ?, ?)
CoreData: sql: INSERT INTO ZREADER(Z_PK, Z_ENT, Z_OPT, ZAGE, ZNAME) VALUES(?, ?, ?, ?, ?)
CoreData: sql: INSERT INTO ZREADER(Z_PK, Z_ENT, Z_OPT, ZAGE, ZNAME) VALUES(?, ?, ?, ?, ?)
```



```
CoreData: annotation: Core Data multi-threading assertions enabled.
CoreData: annotation: Connecting to sqlite database file at "/Users/dongshuju/Library/Developer/CoreSimulator/Devices/D3B19B70-9FFB-4DCF-9B56-3065EF80EEA0/data/Containers/Data/Application/B5C1789B-05F8-4A30-95E0-2DD8D114B9D4/Library/Application Support/CoreDataStack.sqlite"

CoreData: annotation: creating schema.

CoreData: sql: pragma page_size=4096
CoreData: sql: pragma auto_vacuum=2
CoreData: sql: BEGIN EXCLUSIVE
CoreData: sql: SELECT TBL_NAME FROM SQLITE_MASTER WHERE TBL_NAME = 'Z_METADATA'
CoreData: sql: CREATE TABLE ZBOOK ( Z_PK INTEGER PRIMARY KEY, Z_ENT INTEGER, Z_OPT INTEGER, ZPUBLICDATE TIMESTAMP, ZBOOKNAME VARCHAR, ZCATEGORY VARCHAR ) 
CoreData: sql: CREATE TABLE ZREADER ( Z_PK INTEGER PRIMARY KEY, Z_ENT INTEGER, Z_OPT INTEGER, ZAGE INTEGER, ZNAME VARCHAR ) 

CoreData: annotation: Creating primary key table.

CoreData: sql: CREATE TABLE Z_PRIMARYKEY (Z_ENT INTEGER PRIMARY KEY, Z_NAME VARCHAR, Z_SUPER INTEGER, Z_MAX INTEGER)
CoreData: sql: INSERT INTO Z_PRIMARYKEY(Z_ENT, Z_NAME, Z_SUPER, Z_MAX) VALUES(1, 'Book', 0, 0)
CoreData: sql: INSERT INTO Z_PRIMARYKEY(Z_ENT, Z_NAME, Z_SUPER, Z_MAX) VALUES(2, 'Reader', 0, 0)
CoreData: sql: CREATE TABLE Z_METADATA (Z_VERSION INTEGER PRIMARY KEY, Z_UUID VARCHAR(255), Z_PLIST BLOB)
CoreData: sql: SELECT TBL_NAME FROM SQLITE_MASTER WHERE TBL_NAME = 'Z_METADATA'
CoreData: sql: DELETE FROM Z_METADATA WHERE Z_VERSION = ?
CoreData: sql: INSERT INTO Z_METADATA (Z_VERSION, Z_UUID, Z_PLIST) VALUES (?, ?, ?)
CoreData: sql: SELECT TBL_NAME FROM SQLITE_MASTER WHERE TBL_NAME = 'Z_MODELCACHE'
CoreData: sql: CREATE TABLE Z_MODELCACHE (Z_CONTENT BLOB)
CoreData: sql: INSERT INTO Z_MODELCACHE (Z_CONTENT) VALUES (?)
CoreData: sql: COMMIT
CoreData: sql: pragma journal_mode=wal
CoreData: sql: pragma recursive_triggers=1
CoreData: sql: pragma journal_mode=wal
CoreData: sql: SELECT Z_VERSION, Z_UUID, Z_PLIST FROM Z_METADATA
CoreData: sql: SELECT TBL_NAME FROM SQLITE_MASTER WHERE TBL_NAME = 'Z_METADATA'
CoreData: sql: SELECT TBL_NAME FROM SQLITE_MASTER WHERE TBL_NAME = 'Z_MODELCACHE'
CoreData: sql: BEGIN EXCLUSIVE
CoreData: sql: SELECT Z_MAX FROM Z_PRIMARYKEY WHERE Z_ENT = ?
CoreData: sql: UPDATE OR FAIL Z_PRIMARYKEY SET Z_MAX = ? WHERE Z_ENT = ? AND Z_MAX = ?


CoreData: sql: COMMIT
CoreData: sql: BEGIN EXCLUSIVE
CoreData: sql: INSERT INTO ZREADER(Z_PK, Z_ENT, Z_OPT, ZAGE, ZNAME) VALUES(?, ?, ?, ?, ?)
CoreData: sql: INSERT INTO ZREADER(Z_PK, Z_ENT, Z_OPT, ZAGE, ZNAME) VALUES(?, ?, ?, ?, ?)
CoreData: sql: INSERT INTO ZREADER(Z_PK, Z_ENT, Z_OPT, ZAGE, ZNAME) VALUES(?, ?, ?, ?, ?)
CoreData: sql: INSERT INTO ZREADER(Z_PK, Z_ENT, Z_OPT, ZAGE, ZNAME) VALUES(?, ?, ?, ?, ?)
CoreData: sql: INSERT INTO ZREADER(Z_PK, Z_ENT, Z_OPT, ZAGE, ZNAME) VALUES(?, ?, ?, ?, ?)
CoreData: sql: INSERT INTO ZREADER(Z_PK, Z_ENT, Z_OPT, ZAGE, ZNAME) VALUES(?, ?, ?, ?, ?)
CoreData: sql: INSERT INTO ZREADER(Z_PK, Z_ENT, Z_OPT, ZAGE, ZNAME) VALUES(?, ?, ?, ?, ?)
CoreData: sql: INSERT INTO ZREADER(Z_PK, Z_ENT, Z_OPT, ZAGE, ZNAME) VALUES(?, ?, ?, ?, ?)
CoreData: sql: INSERT INTO ZREADER(Z_PK, Z_ENT, Z_OPT, ZAGE, ZNAME) VALUES(?, ?, ?, ?, ?)
CoreData: sql: INSERT INTO ZREADER(Z_PK, Z_ENT, Z_OPT, ZAGE, ZNAME) VALUES(?, ?, ?, ?, ?)
CoreData: sql: COMMIT
CoreData: sql: pragma page_count

CoreData: annotation: sql execution time: 0.0002s
CoreData: sql: pragma freelist_count
CoreData: annotation: sql execution time: 0.0003s
```