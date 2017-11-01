## RoomLayout Object

Each room has a corresponding `RoomLayout` object which can be retrieved with `Room.getLayout(roomname)`. The layouts themselves are stored as costmatrixes inside of a segment.

Generally speaking the layouts are created once by the [layout program](https://github.com/ScreepsQuorum/screeps-quorum/blob/master/src/programs/city/layout.js).

When working on Layouts changes are not actually persisted until the `save` function is called.

* `planStructureAt (structureType, x, y, overrideRoads = false)` - adds a structure to the layout. If another structure is already planned there it will return an error, although it can be set to override roads.
* `getStructureAt (x, y)` - returns the structure type planned at the specified coordinates, if there is one.
* `getAllStructures ()` - returns an object with each structure type as a key that points to an array of `RoomPosition` objects.
* `clear ()` - resets the room to a blank slate (note that `save` must be called to persist this change).
* `save ()` - flushes the current layout to memory. If the object is discarded without calling save then none of the layout changes will be persisted.
* `isPlanned ()` - returns true if there is a room layout planned for this room.
* `visualize ()` - displays the current layout using the `RoomVisual` api.
