# Direct approach

I was struggling with the complexity of a prior version and decided to take a fresh and direct approach.

It works quite well with my interleaved + random bytes test file. What tripped the prior version was the fact that all the random bytes caused conflicts: missing `startIndexes` and duplicate chain links.

The solution here is simple: trust the `NoteTable`. Don't look for duplicates.

The result is quite good. Though I've yet to fully test it.

The drawback is that we don't get the assurance that a `startIndex` is correct from the `indexTable`. We just have to go ahead and read the chain.

```c
// C-Pak SRAM is 32 KiB
uint8_t SRAM[32768] = {0};

/*
    0x01 = IndexTable 1, Secured chain slot
    0x02 = IndexTable 2, Secured chain slot
    0x04 = 
    0x08 = 
    0x10 = 
    0x20 = 
    0x40 = 
    0x80 = 
*/
uint8_t iFlags[128] = {0};

uint8_t check() {
    // Check all startIndexes in NoteTable
    for(uint8_t i = 0; i < 16; i++) {
        // Read startIndex value from each NoteEntry
        uint8_t si = SRAM[0x307 + i*32];
        // If present & valid, attempt to read list
        if(si >= 0x05 && si <= 0x7F) {
            uint8_t ci = si, ni, valid = 0;
            while(ci != 1) {
                // Get nextIndex value from Primary iTable
                ni = SRAM[0x101 + ci*2];
                // Reached a valid end point
                if(ni == 1) {valid = 1; break;}
                // Error: Value outside range 
                if(ni > 0x7F || ni < 0x05) break;
                // Error: Reverse order, Mostly impossible
                if(ni < ci) break;
                // Move nextIndex to currentIndex
                ci = ni;
            }
            // Valid chain found in Primary iTable
            // Let's mark them as safe!
            if(valid) {
                // Reset currentIndex to the start
                ci = si;
                // Output sequence to screen
                printf("p[ ");
                // Repeat the loop again
                while(ci != 1) {
                    ni = SRAM[0x101 + ci*2];
                    // Mark secured indexes (Primary)
                    iFlags[ci] |= 1;
                    printf("%02X ", ci);
                    ci = ni;
                }
                printf("]\n");
            // Check backup if valid chain wasn't found
            } else {
                // Same loop as before
                ci = si;
                while(ci != 1) {
                    // This time target the backup
                    ni = SRAM[0x201 + ci*2];
                    if(ni == 1) {valid = 1; break;}
                    if(ni > 0x7F || ni < 0x05) break;
                    if(ni < ci) break;
                    ci = ni;
                }
                // Valid chain found in Backup iTable
                // Let's mark them as safe!
                if(valid) {
                    ci = si;
                    printf("B[ ");
                    while(ci != 1) {
                        // Target backup location
                        ni = SRAM[0x201 + ci*2];
                        // Mark secured indexes (Backup)
                        iFlags[ci] |= 2;
                        printf("%02X ", ci);
                        ci = ni;
                    }
                    printf("]\n");
                }
            }
        }
    }
    // Rebuild IndexTable (clear any invalid data)
    for(int i = 0; i < 128; i++) {
        // If backup valid and primary not, restore backup
        if(i >= 5 && !(iFlags[i]&1) && iFlags[i]&2) {
            SRAM[0x101 + i*2] = SRAM[0x201 + i*2];
        }
        // Reset any invalid slot
        else if(i >= 5 && !(iFlags[i]&1)) {
            SRAM[0x101 + i*2] = 0x03;
        }
        // These bytes will be 0 on official C-Pak
        // This actually does repairs that libultra can't!
        if(SRAM[0x100 + i*2]) SRAM[0x100 + i*2] = 0x00;
    }
    // Reset unused bytes; They should be 0
    // Prevents garbage accumulation, avoids confusion
    if(SRAM[0x103]) SRAM[0x103] = 0x00; // pg 1
    if(SRAM[0x105]) SRAM[0x105] = 0x00; // pg 2
    if(SRAM[0x107]) SRAM[0x107] = 0x00; // pg 3
    if(SRAM[0x109]) SRAM[0x109] = 0x00; // pg 4
    // TEMP: erase checksum to avoid confusion
    if(SRAM[0x101]) SRAM[0x101] = 0x00;
}
```

Update: Yeah, just what I was worried about. It fails the _Converging Dupe_ test. I then fixed it by checking for dupe flags. And... then it broke my original interleaving test.

The solution seems to be that I need to erase orphan chains _before_ I get the dupelist.