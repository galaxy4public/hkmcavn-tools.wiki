Each encrypted file in the firmware distribution has the metadata structure appended at the end.  The size of that structure is 16420 bytes and it contains the signature of the metadata structure along with the padding bytes used to implement incomplete block decryption and a set of sha256 check sums across different parts of the file.  This page describes the structure in detail.

| Offset | Length | Value | Description
| :----: | :----: | :---: | :----------
| 0 | 2 | `TE` | The metadata structure magic signature
