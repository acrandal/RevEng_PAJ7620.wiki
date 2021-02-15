# Gesture Mode Features #

### Wave Count ###

Bank 0 - 0xB7 - [3:0] - "WaveCount"

Counts the quantity of "waves" (passes left/right) of an object. This returns a value 0..15. The register can be called any time, even during the wave gesture is ongoing. For example, you can query wave count multiple times while the user is still waving and get increasing values up to 15.

Important: the wave interrupt will not be thrown until the person *stops* waving. If they keep waving no event will be triggered/thrown, but the wave count register will start counting as soon as they start waving.

***

### No Object Count ###

Bank 0 - 0xB8 - [7:0] - "NoObjectCount"

Counts a number of ticks since there was no object in view. Register mentioned in v1.0 datasheet. A "tick" is around 7.28ms, experimentally derived in "normal" speed (didn't try game mode where the R_IDLE time is set faster).

Exposed in API as: int getNoObjectCount();

***

### No Motion Count ###

Bank 0 - 0xB9 - [7:0] - "NoMotionCount"

Counts a number of ticks since an object in view was moving. No definition of "moving" available, but likely some threshold on quantity of changes in pixels.

Errata: Returns a value in range 0..12 instead of 0..255. My code seems fine, so I'm not sure why it caps out at 12 (0x0C).