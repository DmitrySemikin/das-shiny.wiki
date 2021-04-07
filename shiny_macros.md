# Shiny Macros #


* `PROFILE_UPDATE()`
* `PROFILE_SET_DAMPING(floatfrom0to1)`
* `PROFILE_GET_DAMPING()`
* `PROFILE_OUTPUT(filename)`
* `PROFILE_OUTPUT_STREAM(stream)`

* `PROFILE_GET_TREE_STRING()` // C++
* `PROFILE_GET_FLAT_STRING()` // C++

* `PROFILE_DESTROY()`
* `PROFILE_CLEAR()`
* `PROFILE_SORT_ZONES()`


* `PROFILE_GET_TOTAL_TICKS_CUR()`
* `PROFILE_GET_TOTAL_TICKS()`
* `PROFILE_GET_PROFILED_TICKS_CUR()`
* `PROFILE_GET_PROFILED_TICKS()`
* `PROFILE_GET_UNPROFILED_TICKS_CUR()`
* `PROFILE_GET_UNPROFILED_TICKS()`
* `PROFILE_GET_SHARED_TOTAL_TICKS_CUR(name)`
* `PROFILE_GET_SHARED_TOTAL_TICKS(name)`
* `PROFILE_GET_SHARED_SELF_TICKS_CUR(name)`
* `PROFILE_GET_SHARED_SELF_TICKS(name)`

* `PROFILE_IS_SHARED_SELF_BELOW(name, floatfrom0to1)`
* `PROFILE_IS_SHARED_TOTAL_BELOW(name, floatfrom0to1)`

* `PROFILE_END()`
* `PROFILE_BEGIN( name )`

* `PROFILE_BLOCK( name )` // C++
* `PROFILE_FUNC()` // C++

* `PROFILE_CODE( code )`

* `PROFILE_SHARED_EXTERN( name )`
* `PROFILE_SHARED_DEFINE( name )`
* `PROFILE_SHARED_BEGIN( name )`

* `PROFILE_SHARED_BLOCK( name )` // C++



/*---------------------------------------------------------------------------*/


#else /* SHINY_IS_COMPILED */


SHINY_INLINE ShinyData GetEmptyData() {
    ShinyData a = { { 0, 0 }, { 0, 0 }, { 0, 0 } };
    return a;
}

#define PROFILE_UPDATE()
#define PROFILE_CLEAR()
#define PROFILE_DESTROY()

#define PROFILE_SET_DAMPING(x)
#define PROFILE_GET_DAMPING()			0.0f

#define PROFILE_OUTPUT(x)
#define PROFILE_OUTPUT_STREAM(x)
#define PROFILE_GET_TREE_STRING()		std::string()
#define PROFILE_GET_FLAT_STRING()		std::string()

#define PROFILE_BEGIN(name)
#define PROFILE_BLOCK(name)

#define PROFILE_FUNC()
#define PROFILE_CODE(code)				do { code; } while (0)

#define PROFILE_SHARED_GLOBAL(name)
#define PROFILE_SHARED_MEMBER(name)
#define PROFILE_SHARED_DEFINE(name)
#define PROFILE_SHARED_BEGIN(name)
#define PROFILE_SHARED_BLOCK(name)

#define PROFILE_GET_SHARED_DATA(name)	ShinyGetEmptyData()
#define PROFILE_GET_ROOT_DATA()			ShinyGetEmptyData()


#endif /* SHINY_IS_COMPILED */


#endif /* SHINY_MACROS_H */
