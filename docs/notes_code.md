---
icon: simple/markdown
---

# Notes on the coding environment

## Debug prints

Debug prints can be enabled in a main executable by defining the DEBUG compile time constant (at the top the file, before including headers of the library).

``` Cpp
# define DEBUG 1
```

When using CMake to generate build files, this line in CMakeLists.txt adds the flag

``` CMake
add_compile_options(-DDEBUG=1)
```

If it is enabled, some functions will print Debug info.

## Newton iterations convergence info

Similarly, Newton convergence info can be enabled using the NEWTON_DEBUG compile time constant.
