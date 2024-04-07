# C-Pak Assumptions

In short, we can afford to directly act out any necessary repairs on the data without having to first verify that the data is what it claims to be - _it can only be a C-Pak filesystem_.

Unlike the [MPKEdit](https://github.com/bryc/mpkedit) web app, which uses stricter file detection, a Controller Pak library running on N64 hardware does not need the same verbosity - we can afford to be more trusting in the data (trust but verify). This is because we know the C-Pak data should have a filesystem, and there is only one possible structure for that filesystem. The filesystem is either fully valid or may have some amount of discrepancies, and it is in our best interest to salvage as much valid data as possible, while repairing any data errors.

The reason MPKEdit cannot afford that same leniency is because any file can be loaded into the app, and it must be able to differentiate between multiple supported file formats. Certain data errors that _should_ be recoverable can drastically interfere with file detection heuristics (unfortunately the C-Pak filesystem wasn't designed as rigidly as possible). And lowering the strictness of the detection will also lower the confidence of the detection. In any case, this is just to say that uncompromising filesystem operations are relevant in [libdragon](https://github.com/DragonMinded/libdragon), but are not problematic for MPKEdit. Moving on.

# Step 1

The first thing to do when checking a C-Pak is to **read the NoteTable**. The `NoteTable` contains 16 `NoteEntry` structures. The most important variables it contains are the `startIndex`, the `gameCode` and the `publisherCode`.

The `startIndex` is a pointer into the `IndexTable`, to obtain a 'chain' (aka sequence or linked list) of _indexes_ which define how each Note's pages are allocated.

The list of `startIndexes` obtained from the `NoteTable` should be cross-referenced with an independent list of `startIndexes` obtained from the `IndexTable`. This in theory can help allow us to identify any isolated chains.

Furthermore, empty note slots are identified by a `gameCode` and `publisherCode` of `0`, as well as a `startIndex` of `0`. That is to say, a Note is only valid when these variables are non-zero. A `startIndex` must be in the range of `5-127`.

# Step 2

When we have the `startIndexes` of the NoteTable, we also want the `startIndexes` of the IndexTable. Only the `startIndexes` that are found in both lists can be considered reliable.