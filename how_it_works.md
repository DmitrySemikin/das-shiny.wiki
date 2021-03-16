# How It Works #

Main public macros: `PROFILE_BEGIN( name )` and `PROFILE_END()`.

They expand to:

```
PROFILE_BEGIN(Hello_World__This_is_Shiny);
```

to (some formatting added):

```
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