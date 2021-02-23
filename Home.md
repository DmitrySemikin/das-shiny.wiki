# TODO #

* Combine all "config" headers into one (or rename them). Basically only "config_cmake.h" is real config.
* Get rid of "config_cmake.h". Configuration should be done based on compiler specific defines (like `_MSCVER`) if any.
* Combine headers and sources in src directory.
* Combine all sources into single source and all headers into single header. This should make it
  simple to just add those two files into any project without need to mess with CMake, if one does not use it.
* Configure version of the project in the CMakeLists
* Reorganize CMakeLists the way I like it. Remove configuration variables, which are not used.
* Rename defines for standard types (like uint32) with the "shiny" in their names.
* Extract existing examples into separate SMakeLists.txt (subdirectories). Make their build conditional.
* Reshape the directory structure, project structure etc the way I like it. Rename the symbols the way I like it.
* Make sure, it is useable by both: C and C++.

---------------------------------------

* Create github pages website
* Create doxigen documentation
* Configure CI
* Try to test it with different compilers and cmake versions.
* Provide docs.
* Provide examples.
* Provide tests.
