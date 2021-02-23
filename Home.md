# TODO #

* Configure version of the project in the CMakeLists
* Combine all "config" headers into one (or rename them). Basically only "config_cmake.h" is real config.
* Get rid of "config_cmake.h". Configuration should be done based on compiler specific defines (like `_MSCVER`) if any.
* Remove configuration from CMakeLists.txt.
* Combine headers and sources in src directory.
* Combine all sources into single source and all headers into single header. This should make it
  simple to just add those two files into any project without need to mess with CMake, if one does not use it.
* Rename defines for standard types (like uint32) with the "shiny" in their names.
* Extract existing examples into separate CMakeLists.txt (subdirectories). Make their build conditional.
* Rename the symbols the way I like it.
* Make sure, it is useable by both: C and C++.

---------------------------------------

* Create github pages website
* Create doxigen documentation
* Configure CI
* Try to test it with different compilers and cmake versions.
* Provide docs.
* Provide examples.
* Provide tests.
