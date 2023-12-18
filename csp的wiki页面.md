# 构建

在 `csp` 的[box_calendar](https://github.com/taynpg/csp/tree/main/box_calendar)模块使用了[sxtwl_cpp](https://github.com/taynpg/sxtwl_cpp)库后的版本中，

由于`csp`使用了：`git submodule add https://github.com/taynpg/sxtwl_cpp 3rd/sxtwl_cpp`，

因此在拉取代码时需要使用：`git clone --recursive https://github.com/taynpg/csp`，

或者未使用`--recursive`，则用：`git submodule update --init --recursive`