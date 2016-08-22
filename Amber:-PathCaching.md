# PathCaching suite

Amber uses a global cache to store serialized paths in `Memory.pathCache`. These paths are generated from the native `.findPathTo` or `PathFinder` methods and then serialized into memory with `Room.serializePath`.

All paths are keyed in the cache by an identifier that includes the start and end:
`<start.x>x<start.y><start.roomName>$<end.x>x<end.y><end.roomName`

When a creep requests a path from point A to point B, it first checks the cache for the key matching those locations as above. If it does not find it, it will generate a new path and serialize that into the cache for that key.

## Cache Invalidation

Currently, Amber uses a basic but effective cache invalidation strategy based on the following constants:

CLEANUP_INTERVAL = 2000 ticks

CACHE_STALE_LIMIT = 2000 ticks

CACHE_MAX_SIZE = 1500

Every 2000 ticks in the main loop, it will call `cleanCache` directly on the cache, which will remove all path entries that are older than 2000 ticks. In addition, whenever a new path is added, if the current number of paths is greater than 1500 rows, it will also clean the cache.

When a path is requested and found in the cache, but it was last used more than 2000 ticks ago, it is treated as stale and another path is requested from `PathFinder`

This algorithm can certainly be improved, but this does a decent job of both limiting the cache size, and keeping it up to date.