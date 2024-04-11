# IndexTable Backup

The act of handling the backup IndexTable is a bit more complicated than I thought, so it will help to have some notes.

## The libultra oversight

The filesystem contains two identical copies of the `IndexTable`, the latter being used as a backup. The `IndexTable` contains an 8-bit checksum, however if you destroy both checksums, in libultra, the data can still be found to be valid, and the checksum will simply be "fixed" to its intended value.

This does not mean that libultra completely ignores the checksum. The checksum is used to control whether the backup is needed. If the first checksum is invalid, the backup is used. If both checksums are invalid.... the backup is still used.

This is the source of the oversight. If we replace the backup with zeroes or random bytes, even if the primary is 99.9% valid aside from the checksum, all data will be lost.

In essence, they missed an opportunity to use a "complementary" (aka logical `OR`) backup system, wherein if a valid file exists in either primary or backup, it can be recovered. This is what we want to implement.

## Potential issues.

One of the potential problems with this approach is the concern of overlapping valid files. In practice, it may be very unlikely, but it should be analyzed.