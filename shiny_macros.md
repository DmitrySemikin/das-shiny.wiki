# Shiny Macros #

* Macros to instrument the code
  * [`PROFILE_FUNC()`](#profile_func) (C++ only) - Profile till the end of
    the block and take function name as name of zone. Intended to be used
    at the beginning of the function to profile this function.
  * [`PROFILE_BLOCK( name )`](#profile_block) (C++ only) - Profile till the
    end of the code block.
  * [`PROFILE_BEGIN( name )`](#profile_begin-profile_end), [`PROFILE_END()`](#profile_begin-profile_end) - Profile from "BEGIN" to "END".
  * [`PROFILE_CODE( code )`](#profile_code) - Profile simple one line piece
    of code (e.g. function call).
  * [`PROFILE_SHARED_DEFINE( name )`](#profile_shared_define) - Define zone
    shared by several code regions. Used together with other "SHARED" macros.
  * [`PROFILE_SHARED_EXTERN( name )`](#profile_shared_extern) - Declare
    extern "shared" zone defined in other source file using
    `PROFILE_SHARED_DEFINE`.
  * [`PROFILE_SHARED_BEGIN( name )`](#profile_shared_begin) - begin profiling
    code region for "shared" zone defined or declared previously in this
    source file. Code region spans till next `PROFILE_END()`.
  * [`PROFILE_SHARED_BLOCK( name )`](#profile_shared_block) (C++ only) - same
    as `PROFILE_SHARED_BEGIN`, but spanns till the end of code block.

* Macros to calculate intermediate profiling results
  * [`PROFILE_UPDATE()`](#profile_update) - Update profile counters based on
    collected information. Should be called before printing or quering
    profiling results.
  * [`PROFILE_SET_DAMPING(floatfrom0to1)`](#profile_set_damping) - Set value
    of damping (influences calculation of average value, when calling "update"
    multiple times).
  * [`PROFILE_GET_DAMPING()`](#profile_get_damping) - get current value of
    damping.

* Macros to output formatted profiling results as text
  * [`PROFILE_OUTPUT(filename)`](#profile_output) - Output profiling results
    into a file. Pass `NULL` as an argument to print results into stdout.
  * [`PROFILE_OUTPUT_STREAM(stream)`](#profile_output_stream) - Print profilng
    results into C `FILE` object.
  * [`PROFILE_GET_TREE_STRING()`](#profile_get_tree_string) (C++ only) - get
    profiling results formatted as tree as C++ `std::string` object.
  * [`PROFILE_GET_FLAT_STRING()`](#profile_get_flat_string) (C++ only) - get
    profiling results formatted as flat list as C++ `std::string` object.

* Tool macros: cleanup etc.
  * [`PROFILE_DESTROY()`](#profile_destroy) - destroy all dynamically
    allocated objects to reclaim memory. Usually not needed.
  * [`PROFILE_CLEAR()`](#profile_clear) - clear collected profiling valuues.
    Next "update" will behave as if it were done first time.
  * [`PROFILE_SORT_ZONES()`](#profile_sort_zones) - TODO: Find out, why it is
    in the API.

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
