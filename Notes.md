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

We will use the following randomly-generated `IndexTable` as an example to explain things:

![image](https://github.com/bryc/CPak-Lib-Sim/assets/1408749/1b49e54c-6b1b-490f-8bc0-9c40af97666e)

Linked lists are essentially connected sequences of numbers. A value of `5-127` in the table represents the _next node_ in the sequence. A value of `1` represents the _final node_ in a sequence. A value of `3` is merely unallocated space that can be used.

**So how do we read this data?**

We can quickly determine the expected number of chains by counting the occurrences of `1` in the table. This works because the **end value** is essential for linked lists to function, as it's the only way to determine the end of the sequence.

![image](https://github.com/bryc/CPak-Lib-Sim/assets/1408749/24690a8b-da6f-4be1-9d83-51fb2a5cfe46)

The coloring of the cells shows which chain each cell belongs to. This is just a visual aid, to show what the result of parsing the table would look like. There are five occurrences of `1`, and so there are five distinct colors to label each chain. The allocation of each cell would normally be incremental, but this `IndexTable` was randomly generated to better test our implementation.

So, to recap: we can easily identify the `lastIndex` in a sequence, as its value is always `1`. But what about the `startIndex`? How do we get the full list of numbers?

Going backwards is technically inefficient, as it would require a backtracking algorithm (finding the previous number requires searching for a reference to the current number). It would be more efficient if we could just use the `startIndex`, because each node contains a direct link to the next node in the sequence.

Finding the start value is less obvious than finding the end value, but fortunately there's an efficient way to do it all in a single loop.

We define an array called `foundIndexes`, give it a size of `128`, and initialize it to `0` (or `false`). The keys of this array correspond 1:1 to the keys of the `IndexTable`. The difference is that the value is merely a true/false value representing whether or not that particular index is a `startIndex`.

We then loop over the IndexTable, and for every value found, we set its address in `foundIndexes` to `1`. We are in fact storing the inversion of what we want: `TRUE` here means it is not a startIndex, `FALSE` means it is. The idea is that any address that remains `0` will be a `startIndex`.

We also must check if a value is `3`, because in this case, we want to set its _address_ to `1`. After this initial loop is finished, any value with a `0` will correctly identify a `startIndex`.

We then need to use the `NOT` operator to identify them. Here's the C code for that:

```c
char foundIndexes[128] = {0}; // define array, init to zero
for(int i = 5; i < 128; i++) // *2 in real
{
    char c = IndexTable[i]; // get our nextIndex
    if(c == 3) c = i; // if 3 found, use its address
    foundIndexes[c] = 1; // 'cross out' address
}
// print any indexes that weren't found - these are the startIndexes
for(int i = 5; i < 128; i++)
{
    if(!foundIndexes[i]) printf("%02X ", i);
}
```

So, at this point we found 3 things:

* Number of chains based on **end values** found
* Number of chains based on **start values** found
* **Start value** - which allows us to navigate the chain

The next step will be to navigate the chains, and in doing so, we will identify the members of each chain, and whether or not any invalid values occured (based on rules).

But before that, we need to answer a question: **What about orphaned start values?**

An orphan is a special case of a `startIndex`. A separate data structure called the `NoteTable` will actually **store the `startIndex` for all Notes on the C-Pak**. 

Effectively, this means we don't need to do the above procedure to _obtain_ the startIndexes.

Rather, this procedure is done to _verify_ the NoteTable's startIdexes. And it can identify 'orphans'. An orphan is a chain in the IndexTable without a corresponding Note file. In such a case, it is inaccessible, and has no associated metadata, and therefore should be deleted.

# Step 4

We should implement a list of NoteTable entry points into the IndexTable. From this we can verify startIndexes and be ready to erase any orphans.

However, the most important part of this step will be to actually parse each chain.

We will need ways to identify bad chains:

* Chains that don't end. (Is it possible to encounter, if there's a 1:1 counts of firstIndexes to lastIndexes?)
* Chains that loop.
* Chains that connect to other chains.
* etc

### Orphan chains

Orphan chains can only be found by referencing a 'master list' of startIndexes. That is to say, an orphaned chain is still a valid chain, with a valid `startIndex`. Only when we can verify the startIndexes with a separate list, can we determine if there are any orphans.

### Count mismatch between startIndexes and lastIndexes

A mismatch between the number of startIndexes and lastIndexes has the potential to be a good indicator of 'correctness'.

There is a slight chance that a 'valid' example may be found that disproves this rule, however I struggle to find one.

### `nextIndex` values cannot repeat.

I believe it is _impossible_ for two nodes to have the same `nextIndex` value. Because it would imply convergence/collision of two paths into one.

### The "No Leftovers" rule

If the startIndexes are consistent (and there are no orphans), we can assume that every number that is used between 5-127 is part of a valid chain.

This does not necessarily mean that every chain has a valid end, however if the number of lastIndexes is equal to the startIndexes - it is very likely that all startIndexes lead to an end value.

There is one exception to this rule: The _Ouroboros state_ - basically, if the final value points to the first value, then no `startIndex` can be found.
This means that there is no real 'entry point'.

## Algorithm Outline

1. Isolate list of `startIndexes` from the `IndexTable`
2. Confirm that the `NoteTabe`'s "master list" of `startIndexes` matches `IndexTable` results
3. For any `startIndex` not within  the `NoteTable`, erase its sequence
4. Check every `startIndex` chain.


## Finding problems in a chain

It is clear that replacing a `1` with a `3` will cause an easily-detectable error, but it does not help us isolate the affected chain.

For that, it appears that we actually need to iterate all chains and verify that the end-point was reached.

I believe it is impossible for a chain to be longer than 123; there is simply nowhere else to go. The only option would be to attempt to set a `nextIndex` value of 128, instead of the end value of 1, and 128 is an invalid value that will throw an error. But more importantly, this means that we don't need to bother checking the loop counter, and in fact we technically could just use a `while(true)` loop, because the longest path is 123 values long, and it's basically impossible to exceed it due to the fact that finding a 128 will cause an error.

Our goal is to terminate the `while` loop at the earliest signs of a problem. A very likely error would be if we encounter a `0x03` in a sequence, as it is logically impossible for a 3 (free space) to be in a sequence. A value of 0, 2 and 4 also indicate an immediate error. Only values 5-127, inclusive are acceptable `nextIndex` values.

Another thing we cannot have are duplicates. For example, given the sequence `5, 6, 7, 8, 9, 6, 11, 12, 1`, a duplicate of 6 causes an infinite loop if we start at 5. a 9 points to a 6 which brings us back to a value we already encountered.

In fact this particular error would also create an orphan as well. Nothing is pointing to address 10 (which says to go to 11), and as such, becomes a new 'start value' for a chain. This is where the 'master list' comes in to invalidate this orphan and eliminate it.

So in essence, only two checks are needed. Whether the nextIndex is within `5-127`, and whether the `nextIndex` was already seen.

**Further note**: It also makes sense to check whether duplicates exist across each chain. In fact, this may be most efficiently implemented by using bit flags!

# Step 5

List of errors to detect:

* **Anonymous loop (Ouroboros)** - The final value directly points to the start value; resulting in an anonymous orphan. The possibility of such a state violates the "No Leftovers" rule. The only hope is to use the 'master list', and/or investigate further using the emulator.
* **Anonymous loop + orphan** - Similar to the Ouroboros, except an orphan is created.
* Orphanless loop - The final value points to a previous value in the sequence other than the start value. This creates an infinite loop that does not create an orphan.
* Orphan loop - A value other than the final value points to a previous value in the sequence. This creates an infinite loop which creates an orphan chain. The orphan chain must additionally be erased because it does not exist in the NoteTable.