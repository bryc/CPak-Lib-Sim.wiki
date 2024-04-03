# Assumptions

In the context of a real (or emulated) Controller Pak environment, we can make some assumptions that cannot be made in the MPKEdit app.

A Controller Pak is either inserted or it is not. While other types of devices exist, such as the Rumble Pak and Transfer Pak, these can be detected before even needing to access SRAM data itself. When the N64 detects a Controller Pak, there is only one valid data configuration. And this data is either valid or corrupt.

This contrasts to MPKEdit, where the user can supply any file they wish, and multiple levels of checks are performed in order to detect and reject invalid files as early as possible.

And so, simply put, because of the context of the Controller Pak, we do not need to employ rigorous checks - we can immediately assume that the data being supplied should be a valid Controller Pak, and we can immediately check for integrity problems, and attempt to repair when possible.

# Step 1

We are going to ignore the ID checksums for now.

The first thing we should do is actually attempt to **read the NoteTable**.

The `NoteTable` contains 16 `NoteEntry` structures. The most important fields are the `startIndex`, the `gameCode` and the `publisherCode`.

If a given `NoteEntry` has a `startIndex` set to `0`, and both codes are also `0`, we can safely assume that it is **empty** (or free-to-use).

Only when _all three_ fields are non-zero, is a `NoteEntry` considered occupied. And `startIndex` can only be within **5-127** to be considered valid.

A further check can be employed: we can check if the `startIndex` address is occupied within the `IndexTable`.
 * A simple range check can determine if it is valid.
 * If `nextIndex` is not the `lastIndex`, a `while` loop can determine if the chain ends properly.

# Step 2

Unlike the `NoteTable`, which can have all zeroes and still represent a valid initial state, the `IndexTable` requires non-zero values in a valid initial state.

So the next step is to check the `IndexTable`. More specifically, we want to check each of the 128 `IndexUnit` values in the table. There is a checksum as well, but we can ignore it for now.

An `IndexUnit` is simply a 16-bit integer representing the address of the `nextIndex` in a sequence (aka chain or linked-list). If an `IndexUnit` contains a value `5-127`, it is a direct link to another address in the `IndexTable`. Validating linked lists is a bit more involved, so we'll do that later. There are two special values. A value of `1` represents the `lastIndex` in a sequence (end-point). A value of `3` represents empty (or free-to-use) space. A value of `0`, `2`, and `4` is invalid. This is true for `128` and above. Any invalid `IndexUnit` will be individually marked as free space, i.e., changed to a `3`.

* The first `IndexUnit` is a special case, as it holds the checksum of all subsequent `IndexUnit` values. As mentioned earlier, we can skip this for now.
* The next four `IndexUnit` values are **completely ignored**. They should be zero by default, but this is **not enforced**. In the wild, only two patterns of garbage data have ever been found here: `0013 803F 7540 0000` and `0003 0003 0003 0003`. The latter example may have come from emulator bugs that mistakenly wrote `3` here.
  * In theory, we could explicitly sanitize these values to zero if they are not in fact zero. This would help fight against misinterpreting potential garbage data within structs.
* The 5th `IndexUnit` and onward represent real indexes for save data.

Note: The `IndexTable` checksum is actually redundant (really? crazy). If you corrupt it in both the primary and the backup, it simply repairs the checksum. Also, in almost all versions of libultra, only the LSB is written. This means the MSB can be non-zero and wont get caught as an error.


# Step 3

Without further ado, it's time for the linked-list verification code!


