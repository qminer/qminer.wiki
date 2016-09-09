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
