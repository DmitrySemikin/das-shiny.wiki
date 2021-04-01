# How It Works #

These are the main building blocks:

* `Zone` (`ShinyZone`). 

Each object corresponds to the region of code, which we want to
profile. For each region of code being profiled it is declared as
a static object at the beginning of the region (inside the 
macro `PROFILE_BEGIN( name )`.

TODO: Which info does it contain?

TODO: I guess, it should collect information from nodes, when
doing `PROFILE_UPDATE()`.


* `Node` (`ShinyNode`).

This one is the building block for constructing call hierarchy
for the profiled regions.

Nodes need to be created dynamically, when execution flow comes
to the beginning of some zone. To save allocation overhead
`ShinyNodePool`s are defined (managed by `ShinyManager`)
and instead of allocating nodes with malloc(), then are taken
from the pool, when needed.

Nodes are organized into tree-like structure, which is managed
by `ShinyManager`. "Parent" node is the "context" for the
child nodes. Initially manager has root node, which is set
to dummy empty node not related to any zone. Then when execution
hits beginning of some zone for the first time, manager creates
new node, puts as a child to current "context", and makes it
current (i.e. it makes it context for any zone, which
execution meets before the end of current zone). When execution
meets the end of the current zone, it makes the parent "current"
again. At the end, when we exit all zones, the root dummy node
will be current again.

The same zone can be meet by execution flow many times in
context of different other nodes (e.g. same function may
be called from different functions). If the zone is reached
in the context of the same parent several times, then the same
node is used. But if the same zone is reached in context of
different parents, then for each parent separate node will be
created.




Main public macros: `PROFILE_BEGIN( name )` and `PROFILE_END()`.

They expand to:

```C++
PROFILE_BEGIN(Hello_World__This_is_Shiny);
```

to (some formatting added):

```C++
static ShinyZone __ShinyZone_Hello_World__This_is_Shiny = { 
    0LL, 
    0, 
    "Hello_World__This_is_Shiny", 
    { 
        { 0, 0 }, 
        { 0, 0 }, 
        { 0, 0 } 
    } 
}; 

do { 
    static ShinyNodeCache cache = &_ShinyNode_dummy; 
    ShinyManager_lookupAndBeginNode(&Shiny_instance, &cache, &__ShinyZone_Hello_World__This_is_Shiny); 
} while(0)
```

So, the code creates static variable of type `ShinyZone`, initializes `cache` and calls `ShinyManager_lookupAndBeginNode()` on those (and global instance of `ShinyManager`).

So, at the beginning of each code reagion, which needs to be profiled we have 
to static variables: zone (this one is not pointer, but real object) and pointer
to correspnding node, called `cache`. Both these variables are passed to
the function `ShinyManager_lookupAndBeginNode()`, which searches for the node,
which corresponds to this `zone` (in context of parent node, i.e. parent region
being profiled), creates the node if none is found (and puts it in cache),
makes it current and puts profiling data into it.



## Recording Time ##

Initially when execution flow hits some zone, time is recorded into the corresponding
nodes. At the beginning of the Zone the delta of ticks is added to the
`node->_last.selfTicks` of the previous current node (method `ShinyNode_appendTicks`).
At the end of zone the same happens to the current zone. Besides at the beginning
of the Zone also `node->_last.entryCount` of the newly opened node is increased.

To process time information and to assign it back to Zones one needs to call
`PROFILE_UPDATE()`, which in turn calls `shinyManager_update()`.