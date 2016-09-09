## What is paged-BLOB storage?

- The term `BLOB` stands for "**B**inary **L**arge **ob**ject".
- Storage refers to a mechanism for persisting and retrieving the BLOBs to disk.
- "Paged" refers to the way storage interacts with disk. Individual BLOBs are not stored to disk separately, instead they are packed together into pages, which are the smallest units of interaction between memory and disk.

## Storage principle

- Storage maintains a list of files where data is stored. Max-size of files is hard-coded and set to 1GB.
- Each file contains pages.
- All pages are of the same hard-coded length - 8KB.
- **Insert** - When BLOB is inserted into storage, the caller receives a `TPgBlobPt` structure - "pagged-BLOB pointer". It uniquely defines location of the stored buffer.
- **Read** - Caller requests BLOB by providing the `TPgBlobPt` structure. Storage layer finds appropriate file, loads the target page and returns a read-only reference to the exact location of the data.
- **Update** - when caller wants to change existing BLOB, the mechanism tries to store the BLOB in the same page if possible. Otherwise data is inserted into another page. Regardless of this, the caller receives a new value of pointer.
- **Delete** - caller must provide pointer that identifies the data to be deleted. Storage layer then frees up the space in the page that was taken up by the content. It doesn't however delete the internal bookkeeping structure - subsequent calls to access the deleted data will fail. This may change in the future as the structure may be reused.

## How is data stored inside one page?

All pages are of the same length. The layout of the data inside of them is as follows:

| Status flags | Indexing array |Free space | Used space|
|---|-------------|--------|--------|

The order of the items in the "Indexing array" is not the same as the order of the data in the "Used space" region. This can occur after frequent data updates that change BLOB lengths.

### Empty page

Initially, the page is empty, so "Indexing array" and "Used space" have length 0.

### Insert

When new record is entered, a new record is inserted at the end of "Indexing array" and the data is inserted at the end of "Free space" region. Offset of the data from the beginning of the page is then stored into item's indexing-array record.

Subsequent records are processed the same way, so "Free space" region is shrinking from both ends.

Also, since content of the page changed, the dirty flag is set.

### Delete

Let's say we want to delete an item X, which is stored in the middle of the "Used section":

| Status flags | Indexing array |Free space | Used space A | Used space X | Used space B |
|---|-------------|--------|--------|-----|-----|

The system deletes the item by moving "Used space A"  in order to increase the free space without fragmentation. Offsets in "Indexing array" section are updated to reflect the moved data. 

| Status flags | Indexing array |Free space (enlarged) | Used space A | Used space B |
|---|-------------|--------|--------|-----|

Length of the deleted item is set to 0, but it's record is not removed - it remains in the array and might be re-used (not implemented yet).

Also, since content of the page changed, the dirty flag is set.

### Update

Update step tries the following:

- If new data length exactly matches the old one - we are super-lucky and we just overwrite existing data.
- If new data would still fit into the page (if there is enough space left)
    - The old data is first deleted, freeing up more space
    - The new data is stored into "Free space" region, while the existing indexing record is re-used.
- Otherwise:
    - The old data is deleted from current page
    - The new data is stored to another page

### Accessing the data

When caller wants to retrieve the data, it provides storage pointer, which contains item index. This is an index into "Indexing array", where an offset of the data is stored. Using this offset the storage creates read-only access object to raw data, thus skipping costly memory allocation and copying when only read-only access is needed.

