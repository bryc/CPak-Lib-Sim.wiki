# IndexTable Backup

The act of handling the backup IndexTable is a bit more complicated than I thought, so it will help to have some notes.

## The libultra oversight

The filesystem contains two identical copies of the `IndexTable`, the latter being used as a backup. The `IndexTable` contains an 8-bit checksum, however if you destroy both checksums, in libultra, the data can still be found to be valid, and the checksum will simply be "fixed" to its intended value.

This does not mean that libultra completely ignores the checksum. The checksum is used to control whether the backup is needed. If the first checksum is invalid, the backup is used. If both checksums are invalid.... the backup is still used.

This is the source of the oversight. If we replace the backup with zeroes or random bytes, even if the primary is 99.9% valid aside from the checksum, all data will be lost.

In essence, they missed an opportunity to use a "complementary" (aka logical `OR`) backup system, wherein if a valid file exists in either primary or backup, it can be recovered. This is what we want to implement.

## Potential issues.

One of the potential problems with this approach is the concern of overlapping valid files. In practice, it may be very unlikely, but it should be noted.

# Algorithm

The first thing we will want to know is _if the backup differs from the primary_. We can do this on a global scale or a per-index scale.

The next thing we want to know, is how to _best implement the backup_.  If we change one byte and cause a chain-overlap, normally it would force us to invalidate two save files.

However if we recognize that this particular byte is different in the backup, we may be able to directly substitute this value, and perform a "JIT repair".

## So what do we do about overlap conflicts?

So, lets first define what an overlap conflict is.

Essentially, this problem occurs when both the Primary and Backup `IndexTable` contain valid chains, with links that occupy the same space, but aren't identical.

The simplest example would be a C-Pak that contains just one save file. The starting index would have to be the same in both cases, but the path taken, and the length of the chain itself, can differ.

Both chains will be found to be valid, but it's not possible to know which of the valid chains is the correct one without the user trying both, which is not practical.

This is a very rare situation. It's far more likely that a corruption will cause an error, which we can handle. But it helps to know what to do in this scenerio.

## The startIndex diff impossibility rule

The iTable's start indexes must agree with the `NoteTable`'s start indexes. Therefore, it is impossible for a startIndex itself to be valid while overlapping the sequence of another valid sequence. Unless that startIndex also exists as a unique startIndex in the NoteTable. The existence of a false startIndex in both the NoteTable and _only one_ of the IndexTables is quite unlikely. 