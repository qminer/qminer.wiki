QMiner record serialization
========================

QMiner deployments can use custom record definition and serialization. However, generic store is initialized by JSON configuration command and must thus be deterministic.

Memory blocks
--------------

Data for each record is stored inside `TMem` structure, which in turn is stored inside memory blocks. These blocks contain several records. The first and the last block can be partially empty - the first one at the beginning and the last one at the end. When records are deleted from generic store, they can only be deleted from the beggining.

Shared definition
----------------

Each store has its own serializator (`TRecSerializator`) - object that contains serialization instructions like field definitions (name, type, nullable flag, etc.) - `TRecSerializator::TFieldSerialDesc`. 

Serializator's main feature is saving and retrieving data to and from `TMem` structure that represents the record (it basically is wrapped buffer of memory).

Base class `TFieldDesc` already contains a lot of information about a field, but we need to store additional (specific) data in a specialized structure that is stored inside this shared definition. This additional data contains:

- location (byte-offset) and bitmask for checking null bits
- fixed-length/variable-length flag (determines in which part is the field stored - see below)
- offset in fixed-length/variable-index-length part
- flag if string is saved using a codebook
- flag if string is short string (its length will never exceed 256, so it can be saved in a byte, not int as is by default) 

General structure
-----------------

Each record, when serialied into binary BLOB, consists of four parts:

1. **Null flags** - contains flags that mark null fields - one bit per field. Byte offset and bit mask for quick access to this flag is stored inside *shared definition*.
2. **Fixed part fields** - those field types that have fixed width are stored here. Offsets for each field are stored in *shared definition*.
3. **Variable field offsets** - consecutive list of integers that contain offset of field content in the last part of the record.
4. **Variable field content** - this part of the record contains true field content for variable-width fields.

String variations
-----------------

String can be saved in 3 ways:

- **normal serialization** - first one `int` for the length, then zero-terminated string
- **short serialization** - first one `byte` for the length, then zero-terminated string
	- only for strings that wont exceed 256 in length
- **coodebook serialization** - string is not saved in the record as string but as an `int` that is a pointer into codebook. This int is saved in the fixed part of the record.

Example 1
-------

Let's look at an example. The store contains these fields:

1. f1 - `float`
2. f2 - `string`
3. f3 - `string`, nullable
4. f4 - `int`
5. f5 - `boolean`, nullable
6. f6 - `string`, short
7. f7 - `string`, codebook

If the database receives the following record:

	{ "f1" : 44.5, "f2" : "4321", "f3" : "xy", "f4" : 32, "f5" : true, "f6" : "abc", "f7" : ".com" }

1. Part 1 - null bits - 6 bits fit into 1 byte. Since all fields are set, we have only 0 bits.
2. Part 2 - fixed content = 8 + 4 + 1 + 4= 17 bytes
	1. f1 is float (double) = 8 bytes.
	2. f4 is int = 4 bytes.
	3. f5 is boolean = 1 byte.
	4. f7 is int = 4 bytes
3. Part 3 - variable field offsets - 3 * int = 12 bytes
	1. offset for f2 = 0
	2. offset for f3 = 9
	3. offset for f6 = 16
4. Part 4 - variable field content = 9 + 7 + 5 = 21 bytes
	1. contains int(5) + '4'+'3'+'2'+'1'+'\0' = 4+5 = 9 bytes
	2. contains int(3) + 'x'+'y'+'\0' = 4+3 = 7 bytes
	3. contains byte(4) + 'a'+'b'+'c'+'\0' = 1 + 4 = 5 bytes

**Total record length = 1 + 17 + 12 + 21 = 51 bytes**


Alternatively, the following record:

	{ "f1" : 44.5, "f2" : "4321", "f3" : null, "f4" : 32, "f5" : null, "f6" : "abc", "f7" : ".com" }

1. Part 1 - null bits - 6 bits fit into 1 byte. Since fields f3 and f5 are null, it contains value 00010100 = 20.
2. Part 2 - fixed content = 8 + 4 + 1 + 4 = 17 bytes
	1. f1 is float (double) = 8 bytes.
	2. f4 is int = 4 bytes.
	3. f5 is boolean = 1 byte.
	4. f7 is int = 4 bytes
3. Part 3 - variable field offsets - 3 * int = 12 bytes
	1. offset for f2 = 0
	2. offset for f3 = 9
	2. offset for f3 = 9
4. Part 4 - variable field content = 9 + 0 + 8 = 14 bytes
	1. contains int(5) + '4'+'3'+'2'+'1'+'\0' = 4+5 = 9 bytes
	2. contains nothing = 0 bytes
	3. contains byte(4) + 'a'+'b'+'c'+'\0' = 1 + 4 = 5 bytes

**Total record length = 1 + 17 + 12 + 14 = 44 bytes**

## TOAST

Stands for "**T**he **O**versize **A**ttribute **S**torage **T**echnique" and is used when single field becomes too big for storage implementation to handle it.

It means that field value is stored somewhere else, with only a pointer to that location stored in the main record.

When data is stored:

- Original content (say 500kB string) is split into single manageable chunks (e.g. 2kB).
- Each chunk is stored in a separate location.
- Location of chunks are push into an array (`TVec` structure)
- Now this structure is serialized and stored into storage.
- The resulting single location is returned to serializator and is stored inside the main record.

When data is retrieved:

- Get data from the location that is stored inside main record.
- Deserialize it into an array of storage locations.
- For each element (child storage location) of the array fetch the content from the storage and concatenate it into the result
