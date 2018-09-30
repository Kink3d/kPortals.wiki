At runtime the system simply traverses the volume hierarchy to find the lowest subdivision volume that the actor is within bounds of then calculates the differences in visible renderers.

For now, for lack of a better scriptable culling solution, these renderers are simple enabled/disabled to provide “culling”.