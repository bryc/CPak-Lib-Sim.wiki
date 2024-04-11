# Introduction

[MPKEdit](https://github.com/bryc/mpkedit), a web app which can read and modify C-Pak files, allows the user to arbitrarily load files, and must filter between multiple formats. So we needed a way to detect supported files, while rejecting the rest. In contrast to this, a Controller Pak has only one valid data format, and so the concept of "rejecting unsupported files" is irrelevant. Even a completely unrecognizable Controller Pak filled with zeroes or random data should intentionally be turned into an empty, valid C-Pak filesystem. And obviously the web app can't be expected to load a .PDF and have it truncated and reformatted to an empty C-Pak...

Ultimately, because of this design, MPKEdit cannot repair C-Pak data to the same extent as real N64 code could, because major data errors that may still have recoverable data on a real N64, could prevent sufficient detection in MPKEdit. There may still be ways to strike a balance, but that's a later topic.

This topic is about simulating a real N64 environment. We are presupposing that our data can only ever be a Controller Pak, and as such, we are much more lenient on "detection", instead, our focus is to verify and preserve any valid data, while correcting any data errors that would impede the proper function of the filesystem. This includes deleting any data that is corrupt and cannot be repaired automatically.

In any case, I'm going to walk through the procedure of reading and repairing a C-Pak in detail. The logic/algorithm used is original and fully "clean room", as I never used any actual libultra code.

Side note: In some cases a corruption may be repairable _only_ through manual inspection of the data, but this requires much dedication on the user's part. The only thing a C-Pak library can for them is to warn them before performing the operation that will erase the corrupt data. But it is simply not possible to continue to use a C-Pak without first removing the corrupt data. So it's simply best to recommend backing up any important C-Pak data using a flashcart or an adaptor.

<!--

In short, we can afford to directly act out any necessary repairs on the data without having to first verify that the data is what it claims to be - _it can only be a C-Pak filesystem_.

Unlike the [MPKEdit](https://github.com/bryc/mpkedit) web app, which uses stricter file detection, a Controller Pak library running on N64 hardware does not need the same verbosity - we can afford to be more trusting in the data (trust but verify). This is because we know the C-Pak data should have a filesystem, and there is only one possible structure for that filesystem. The filesystem is either fully valid or may have some amount of discrepancies, and it is in our best interest to salvage as much valid data as possible, while repairing any data errors.

The reason MPKEdit cannot afford that same leniency is because any file can be loaded into the app, and it must be able to differentiate between multiple supported file formats. Certain data errors that _should_ be recoverable can drastically interfere with file detection heuristics (unfortunately the C-Pak filesystem wasn't designed as rigidly as possible). And lowering the strictness of the detection will also lower the confidence of the detection. In any case, this is just to say that uncompromising filesystem operations are relevant in [libdragon](https://github.com/DragonMinded/libdragon), but are not problematic for MPKEdit. Moving on.

-->

# Step 1

The first thing to do when checking a C-Pak is to **read the NoteTable**. The `NoteTable` contains 16 `NoteEntry` structures. The most important variables it contains are the `startIndex`, the `gameCode` and the `publisherCode`.

The `startIndex` is a pointer into the `IndexTable`, to obtain a 'chain' (aka sequence or linked list) of _indexes_ which define how each Note's pages are allocated.

The list of `startIndexes` obtained from the `NoteTable` should be cross-referenced with an independent list of `startIndexes` obtained from the `IndexTable`. This in theory can help allow us to identify any isolated chains.

Furthermore, empty note slots are identified by a `gameCode` and `publisherCode` of `0`, as well as a `startIndex` of `0`. That is to say, a Note is only valid when these variables are non-zero. A `startIndex` must be in the range of `5-127`.

# Step 2

When we have the `startIndexes` of the NoteTable, we also want the `startIndexes` of the IndexTable. Only the `startIndexes` that are found in both lists can be considered reliable.