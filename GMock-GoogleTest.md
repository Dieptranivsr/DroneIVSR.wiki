
## Advanced Project

```shell
`dieptt@DESKTOP-BF5GK0T:~/Developments/AdvancedProject$ tree -L 4
.
├── CMakeLists.txt
├── build
├── src
│   ├── CMakeLists.txt
│   ├── calculation
│   │   ├── Calculator.cpp
│   │   └── include
│   │       └── Calculator.hpp
│   └── main.cpp
└── unittests
    ├── CMakeLists.txt
    ├── mocks
    │   └── MockCalculator.hpp
    └── tests
        ├── CalculatorTestSuites.cpp
        ├── CalculatorTests.hpp
        └── main.cpp

7 directories, 10 files
```

## Calculator.cpp
```c++
#include "Calculator.hpp"

int Calculator::add(int a, int b) {
    return a + b;
}

int Calculator::multiply(int a, int b) {
    return a * b;
}
```

## Calculator.hpp
```c++
#pragma once

class Calculator {
 public:
    int add(int a, int b);
    int multiply(int a, int b);
};
```

## src/CMakeLists.txt
```cmake
cmake_minimum_required(VERSION 3.16)

project(project_src VERSION 1.0.0 LANGUAGES CXX)

set(TEST_BINARY_NAME "calculation" CACHE STRING "calculation")

message (STATUS "Building calculation")
add_executable(calculation)
target_sources(calculation PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/calculation/Calculator.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/main.cpp
)

target_link_libraries(calculation
 PUBLIC
    #test-core
)

target_include_directories(calculation
 PUBLIC
    $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}>
    $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/calculation/include>
    #$<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/common/include>
)

target_compile_options(calculation 
 PUBLIC
    -Wno-comment
 PRIVATE
    -Werror=uninitialized
    -Werror=return-type
)

install(TARGETS calculation RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}" COMPONENT test-service)
```
