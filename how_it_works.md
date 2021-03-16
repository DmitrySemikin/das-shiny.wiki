# How It Works #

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