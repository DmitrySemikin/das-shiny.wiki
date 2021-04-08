# Shiny Macros #

* Macros to instrument the code
  * [`PROFILE_FUNC()`](#profile_func) (C++ only)
  * [`PROFILE_BLOCK( name )`](#profile_block) (C++ only)
  * [`PROFILE_BEGIN( name )`](#profile_begin-profile_end), [`PROFILE_END()`](#profile_begin-profile_end)
  * [`PROFILE_CODE( code )`](#profile_code)
  * [`PROFILE_SHARED_EXTERN( name )`](#profile_shared_extern)
  * [`PROFILE_SHARED_DEFINE( name )`](#profile_shared_define)
  * [`PROFILE_SHARED_BEGIN( name )`](#profile_shared_begin)
  * [`PROFILE_SHARED_BLOCK( name )`](#profile_shared_block) (C++ only)

* Macros to calculate intermediate profiling results
  * [`PROFILE_UPDATE()`](#profile_update)
  * [`PROFILE_SET_DAMPING(floatfrom0to1)`](#profile_set_damping)
  * [`PROFILE_GET_DAMPING()`](#profile_get_damping)

* Macros to output formatted profiling results as text
  * [`PROFILE_OUTPUT(filename)`](#profile_output)
  * [`PROFILE_OUTPUT_STREAM(stream)`](#profile_output_stream)
  * [`PROFILE_GET_TREE_STRING()`](#profile_get_tree_string) (C++ only)
  * [`PROFILE_GET_FLAT_STRING()`](#profile_get_flat_string) (C++ only)

* Tool macros: cleanup etc.
  * [`PROFILE_DESTROY()`](#profile_destroy)
  * [`PROFILE_CLEAR()`](#profile_clear)
  * [`PROFILE_SORT_ZONES()`](#profile_sort_zones)

* Macros to query profiling values
  * [`PROFILE_GET_TOTAL_TICKS_CUR()`](#profile_get_total_ticks_cur)
  * [`PROFILE_GET_TOTAL_TICKS()`](#profile_get_total_ticks)
  * [`PROFILE_GET_PROFILED_TICKS_CUR()`](#profile_get_profiled_ticks_cur)
  * [`PROFILE_GET_PROFILED_TICKS()`](#profile_get_profiled_ticks)
  * [`PROFILE_GET_UNPROFILED_TICKS_CUR()`](#profile_get_unprofiled_ticks_cur)
  * [`PROFILE_GET_UNPROFILED_TICKS()`](#profile_get_unprofiled_ticks)
  * [`PROFILE_GET_SHARED_TOTAL_TICKS_CUR(name)`](#profile_get_shared_total_ticks_cur)
  * [`PROFILE_GET_SHARED_TOTAL_TICKS(name)`](#profile_get_shared_total_ticks)
  * [`PROFILE_GET_SHARED_SELF_TICKS_CUR(name)`](#profile_get_shared_self_ticks_cur)
  * [`PROFILE_GET_SHARED_SELF_TICKS(name)`](#profile_get_shared_self_ticks)
  * [`PROFILE_IS_SHARED_SELF_BELOW(name, floatfrom0to1)`](#profile_is_shared_self_below)
  * [`PROFILE_IS_SHARED_TOTAL_BELOW(name, floatfrom0to1)`](#profile_is_shared_total_below)



# Detailed Description #

## Macros to instrument the code ##

#### `PROFILE_FUNC()`

(C++ only)

`PROFILE_FUNC()`


#### `PROFILE_BLOCK(...)`

(C++ only)

`PROFILE_BLOCK( name )`


#### `PROFILE_BEGIN(...)`, `PROFILE_END()`

`PROFILE_BEGIN( name )`

`PROFILE_END()`


#### `PROFILE_CODE(...)`

`PROFILE_CODE( code )`


#### `PROFILE_SHARED_EXTERN(...)`

`PROFILE_SHARED_EXTERN( name )`


#### `PROFILE_SHARED_DEFINE(...)`

`PROFILE_SHARED_DEFINE( name )`


#### `PROFILE_SHARED_BEGIN(...)`

`PROFILE_SHARED_BEGIN( name )`


#### `PROFILE_SHARED_BLOCK(...)`

(C++ only)

`PROFILE_SHARED_BLOCK( name )`



## Macros to calculate intermediate profiling results ##

#### `PROFILE_UPDATE()`

`PROFILE_UPDATE()`


#### `PROFILE_SET_DAMPING(...)`

`PROFILE_SET_DAMPING(floatfrom0to1)`


#### `PROFILE_GET_DAMPING()`

`PROFILE_GET_DAMPING()`



## Macros to output formatted profiling results as text ##

#### `PROFILE_OUTPUT(...)`

`PROFILE_OUTPUT(filename)`


#### `PROFILE_OUTPUT_STREAM(...)`

`PROFILE_OUTPUT_STREAM(stream)`


#### `PROFILE_GET_TREE_STRING()`

(C++ only)

`PROFILE_GET_TREE_STRING()`


#### `PROFILE_GET_FLAT_STRING()`

(C++ only)

`PROFILE_GET_FLAT_STRING()`



## Tool macros: cleanup etc. ##

#### `PROFILE_DESTROY()`

`PROFILE_DESTROY()`


#### `PROFILE_CLEAR()`

`PROFILE_CLEAR()`


#### `PROFILE_SORT_ZONES()`

`PROFILE_SORT_ZONES()`



## Macros to query profiling values ##

#### `PROFILE_GET_TOTAL_TICKS_CUR()`

`PROFILE_GET_TOTAL_TICKS_CUR()`


#### `PROFILE_GET_TOTAL_TICKS()`

`PROFILE_GET_TOTAL_TICKS()`


#### `PROFILE_GET_PROFILED_TICKS_CUR()`

`PROFILE_GET_PROFILED_TICKS_CUR()`


#### `PROFILE_GET_PROFILED_TICKS()`

`PROFILE_GET_PROFILED_TICKS()`


#### `PROFILE_GET_UNPROFILED_TICKS_CUR()`

`PROFILE_GET_UNPROFILED_TICKS_CUR()`


#### `PROFILE_GET_UNPROFILED_TICKS()`

`PROFILE_GET_UNPROFILED_TICKS()`


#### `PROFILE_GET_SHARED_TOTAL_TICKS_CUR(...)`

`PROFILE_GET_SHARED_TOTAL_TICKS_CUR(name)`


#### `PROFILE_GET_SHARED_TOTAL_TICKS(...)`

`PROFILE_GET_SHARED_TOTAL_TICKS(name)`


#### `PROFILE_GET_SHARED_SELF_TICKS_CUR(...)`

`PROFILE_GET_SHARED_SELF_TICKS_CUR(name)`


#### `PROFILE_GET_SHARED_SELF_TICKS(...)`

`PROFILE_GET_SHARED_SELF_TICKS(name)`


#### `PROFILE_IS_SHARED_SELF_BELOW(...)`

`PROFILE_IS_SHARED_SELF_BELOW(name, floatfrom0to1)`


#### `PROFILE_IS_SHARED_TOTAL_BELOW(...)`

`PROFILE_IS_SHARED_TOTAL_BELOW(name, floatfrom0to1)`
