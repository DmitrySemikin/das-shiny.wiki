# Getting started with das-shiny #

das-shiny consists of
* header file, which contains bunch of macros like `PROFILE_BEGIN()`, `PROFILE_END()` and `PROFILE_UPDATE()`.
* several header and source files, which implements functionality exposed by the macros.


## Including das-shiny into project ##

To use das-shiny in your project there are three possibilities:
* If you use CMake based project, then you can just include das-shiny sources as subdirectory
  into your project and refer to corresponding targets to link against it.
* Alternatively you can build shiny using CMake and then refer from your project to 
  include directory and corresponding static library.
* Finally one can add shiny sources and headers directly into her/his project and build everything at once.


## Using das-shiny macros ##

To profile code using das-shiny one needs to add corresponding das-shiny macros to the locations,
which need to be profiled.

Let's consider simple code snippet (it can be located in single file or spread across multiple files):

```C++

void doSmallJob() {
    sleep(1);
}

void doBigJob() {
    sleep(5);
    for (int kk = 0; kk < 5; ++kk) {
        doSmallJob();
    }
}

void doMainJob() {
    doSmallJob();
    doBigJob();
    doSmallJob();
}

int main() {
    doMainJob();
}

```

