
There are 3 different types of TimeSampling in Alembic, all of the numbers are stored internally as seconds.

Time sampling is always strictly monotonically increasing.  

This means that the next sample will always have a greater time than the previous sample.

## Acyclic  

There are no cycles, every time sample available is stored in the samples per cycle.  The time length per cycle is a very large number.

[41.7083, 42.083, 45.8333, 47.916, 50.0]

Assuming 24 fps, this corresponds to frames:

[1001, 1010, 1100, 1150, 1200]

These are the sparse values available.

Since you need to explicitly specify all of the samples available with acyclic it  should be used sparingly. The lookup complexity is O(log(n)) whereas the lookup complexity for the other types is O(1).

## Cyclic

Often used to represent shutter open / shutter close sampling around a particular point in time.  The provided sample times represent the first grouping of samples and the difference between the first and last provided sample can not be greater than the time length per cycle.

Example:

[41.65625, 41.6666, 41.677]

Time length per cycle:  0.041666

Assuming 24 fps this corresponds to frames:
[999.75, 1000.0, 1000.25]

Length per cycle: 1

If a property has 11 samples, then they map to these times in frames:
[999.75, 1000.0, 1000.25,  1000.75, 1001, 1001.25,  1001.75, 1002, 1002.25,  1002.75, 1003]

## Uniform

A simplification of cyclic where there is only 1 sample for the time length per cycle.

Example:

[41.6666]

Time per cycle: 0.041666

Assuming 24 fps this corresponds to frame 1001, and the length per cycle is 1.
If the property has 6 samples then they map to these times in frames:
[1000, 1001, 1002, 1003, 1004, 1005]

## Archive API

Since most properties typically use the same small handful of TimeSampling, the Archive ends up tracking them.

These functions are useful for getting more info about what TimeSampling the IArchive knows about:

[IArchive::getTImeSampling](https://github.com/alembic/alembic/blob/master/lib/Alembic/Abc/IArchive.h#L158)

[IArchive::getNumTimeSamplings](https://github.com/alembic/alembic/blob/master/lib/Alembic/Abc/IArchive.h#L162)

[IArchive::getMaxNumForTimeSamplingsIndex](https://github.com/alembic/alembic/blob/master/lib/Alembic/Abc/IArchive.h#L168)

### Note
The very first TimeSampling index is intrinsic to all Archives and is meant to be used for properties that are NOT intended to be sampled over time, but could still be sampled.  When calculating things like frame ranges of the IArchive we skip over this TimeSampling.
 
A convenience function is also provided in Alembic/Abc/ArchiveInfo.h to get the overall start and end frame in seconds.

See:
[getArchiveStartAndEndFrame](https://github.com/alembic/alembic/blob/master/lib/Alembic/Abc/ArchiveInfo.h#L159)

