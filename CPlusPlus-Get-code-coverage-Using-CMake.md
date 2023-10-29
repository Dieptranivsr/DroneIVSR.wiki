<details>
<summary><b>Table of Contents :point_left:</b></summary>
<!-- MarkdownTOC -->

1. [x] [Displays an indented directory tree](#displays-an-indented-directory-tree)
1. [x] [Script could be run to get Code Coverage report](#script-could-be-run-to-get-code-coverage-report)
1. [x] [Source Code](#source-code)
   1. [x] [CMakeList File of Unittest Project](#cmakelist-file-of-unittest-project)
   1. [ ] [Source of Unittest Project](#source-of-unittest-project)
   1. [ ] [Unittest of Unittest Project](#unittest-of-unittest-project)
</details>

## Code Coverage Report

![image](https://github.com/Dieptranivsr/DroneIVSR/assets/69444682/6e90d35e-143c-450c-8dde-ab0439853f13)
![image](https://github.com/Dieptranivsr/DroneIVSR/assets/69444682/4e33c028-e7d5-4d69-9c8e-098d68e435ef)
![image](https://github.com/Dieptranivsr/DroneIVSR/assets/69444682/fcbad71f-82e9-4b2d-8e44-04db3fd224b9)
![image](https://github.com/Dieptranivsr/DroneIVSR/assets/69444682/1e2a9982-592b-41b7-951f-38fc83b14a74)

## Displays an indented directory tree
```
dieptt3@DESKTOP-BF5GK0T:~/Developments/UnittestProject$ tree -L 4
.
├── CMakeLists.txt
├── README.md
├── get_codecoverage_report.sh
├── src
│   ├── CMakeLists.txt
│   ├── main.cpp
│   └── manager
│       ├── coordinate.cpp
│       ├── coordinate.hpp
│       ├── multiply.cpp
│       └── multiply.h
└── unittests
    ├── CMakeLists.txt
    └── tests
        ├── main.cpp
        └── manager
            ├── CoordinateTests.cpp
            └── ManagerTestSuite.cpp

5 directories, 13 files
```

## Script could be run to get Code Coverage report
```bash
#!/bin/bash

UT_TARGET=test_unittest_bin
UT_FILE=test-unittest
start=$(date +%s.%N)

rm -rf build unittest_cov local
mkdir build && cd build && cmake -D BUILD_UT=On -D GCOV_LIB=/usr/lib/gcc/x86_64-linux-gnu/9/libgcov.a -D ENABLE_CODE_COVERAGE=TRUE .. && echo -e '\n' && \
make test_unittest_bin && cd .. && GCOV_PREFIX=build/unittest_cov ./build/unittests/test-unittest && echo -e '\n' && \
cp -r ${PWD}/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests ${PWD}/build

lcov --rc lcov_branch_coverage=1 --gcov-tool gcov-9 -i -c -o build/init.cov -d ${PWD}/build/ --include '*/src/*' --exclude '*/test/*'
lcov --rc lcov_branch_coverage=1 --gcov-tool gcov-9 -c -o build/run.cov -d ${PWD}/build/ --include '*/src/*' --exclude '*/test/*'
lcov --rc lcov_branch_coverage=1 --gcov-tool gcov-9 -o build/final.cov -a ${PWD}/build/init.cov -a ${PWD}/build/run.cov

genhtml --rc genhtml_med_limit=80 --function-coverage --branch-coverage --highlight --legend ${PWD}/build/final.cov -o ${PWD}/build/report

end=$(date +%s.%N)    
runtime=$(python -c "print(${end} - ${start})")

if [ $? -eq 0 ]; then
    echo -e '\n'
    echo "[================== Unittest Project ==================]"
    echo "[----------] Time: $(TZ=Asia/Ho_Chi_Minh date +%Y-%m-%d\ %H:%M:%S.%6N)"
    echo "[----------] Total Execution Time: $runtime s"
    echo "[----------] You could get lcov report files. "
    echo "[======================================================]"
    exit 0
fi
```

## CMakeList File of Unittest Project

UnittestProject/CMakeLists.txt
```CMake
cmake_policy(SET CMP0048 NEW)

project(test_project)

cmake_minimum_required(VERSION 3.20)

set(CMAKE_CXX_STANDARD 17)

include(GNUInstallDirs)

find_package(GTest REQUIRED)

if (${BUILD_UT} MATCHES "On")
    message (STATUS "Building test_project unittest")
    find_library(GCOV_LIB NAMES gcov)
    link_libraries(${GCOV_LIB})
    #find_library(GCOV_LIBRARY NAMES gcov)
    #link_libraries(${GCOV_LIBRARY})
    add_compile_options(-fprofile-arcs)
    add_compile_options(-ftest-coverage)
    add_compile_options(-DBUILD_UT)
    add_subdirectory(unittests)
else()
    message (STATUS "Building test_project release/debug")
    add_subdirectory(src)
    add_subdirectory(unittests)
endif()

option(ENABLE_CODE_COVERAGE "Enable Code Coverage Flags" FALSE)

set(CODE_COVERAGE_CXXFLAGS "-g;O0;-coverage;-ftest-coverage;-fprofile-arcs;-fprofile-abs-path;-nopipe;" CACHE STRING "Code coverage CXX flags")
set(CODE_COVERAGE_LDFLAGS "-coverage;-ftest-coverage;-fprofile-arcs;" CACHE STRING "Code coverage linker flags")

if(ENABLE_CODE_COVERAGE)
    foreach(_code_coverage_flag IN LISTS CODE_COVERAGE_CXXFLAGS)
        add_compile_options(${_code_coverage_flag})
    endforeach()
    foreach(_code_coverage_flag IN LISTS CODE_COVERAGE_LDFLAGS)
        add_compile_options(${_code_coverage_flag})
    endforeach()
    unset(_code_coverage_flag)
    message(STATUS "Enabling code coverage on all targets, CXX flags: ${CODE_COVERAGE_CXXFLAGS}, LD flags: ${CODE_COVERAGE_LDFLAGS}")
endif()

set(CMAKE_COLOR_DIAGNOSTICS TRUE)
```

UnittestProject/src/CMakeLists.txt
```CMake
cmake_minimum_required(VERSION 3.20)

project(project_src VERSION 1.0.0 LANGUAGES CXX)

set(TEST_BINARY_NAME "test_project" CACHE STRING "test_project")


#target_include_directories(test_project_common
# INTERFACE
#    manager)

#target_link_libraries(test_project_common
# INTERFACE
#    #manager
#)

FILE(GLOB_RECURSE PRJ_SRCS_LIST
    ${CMAKE_CURRENT_SOURCE_DIR}/manager/coordinate.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/manager/multiply.cpp
    #${CMAKE_CURRENT_SOURCE_DIR}/manager/file1.cpp
)

#add_library(test-core-common INTERFACE)

#target_include_directories(test-core-common BEFORE INTERFACE
#    $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}>
#    $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/common/include>
#)

add_library(test-core OBJECT ${PRJ_SRCS_LIST})
target_include_directories(test-core BEFORE INTERFACE
    $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}>
    #$<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/common/include>
)

# target_link_libraries(test-core PRIVATE
#     test-core-common
# )

message (STATUS "Building test_service_app")
add_executable(test_service_app)
target_sources(test_service_app PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/main.cpp
)

target_link_libraries(test_service_app
 PUBLIC
    test-core
)

target_include_directories(test_service_app
 PUBLIC
    $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}>
    #$<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/common/include>
)

target_compile_options(test_service_app 
 PUBLIC
    -Wno-comment
 PRIVATE
    -Werror=uninitialized
    -Werror=return-type
)

install(TARGETS test_service_app RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}" COMPONENT test-service)
```

UnittestProject/unittests/CMakeLists.txt
```CMake
message (STATUS "Building test_unittest_bin")

cmake_policy(SET CMP0048 NEW)
cmake_minimum_required(VERSION 3.20)

project(project_unittest VERSION 1.0.0 LANGUAGES CXX)

find_package(GTest REQUIRED)

FILE(GLOB_RECURSE PRJ_SRCS_LIST
    ${CMAKE_CURRENT_SOURCE_DIR}/../src/manager/multiply.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/../src/manager/multiply.cpp
    #${CMAKE_CURRENT_SOURCE_DIR}/../src/file1.cpp

    #${CMAKE_CURRENT_SOURCE_DIR}/common/*.cpp
    #${CMAKE_CURRENT_SOURCE_DIR}/mocks/*.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/tests/*.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/tests/manager/*.cpp
    #${CMAKE_CURRENT_SOURCE_DIR}/tests/manager/file1.cpp
    #${CMAKE_CURRENT_SOURCE_DIR}/manager/file1.cpp
)

add_executable(test_unittest_bin)
target_sources(test_unittest_bin PUBLIC
    ${PRJ_SRCS_LIST}
)

target_include_directories(test_unittest_bin
 PUBLIC
    #$<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/common>
    $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/tests>
    #$<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/../src/common>
    #$<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/../src/common/include>
    $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/../src/manager>
)

target_link_libraries(test_unittest_bin
 PUBLIC
    GTest::gtest GTest::gtest_main GTest::gmock GTest::gmock_main
)

set_target_properties(test_unittest_bin PROPERTIES
    CXX_STANDARD 17
    OUTPUT_NAME test-unittest
)

install(TARGETS test_unittest_bin RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}" COMPONENT test_unittest)
```

## Source of Unittest Project
UnittestProject/src/manager/multiply.h
```c++
int multiply(int a, int b);

float multiply(float a, float b);

double multiply(double a, double b);
```

UnittestProject/src/manager/multiply.cpp
```c++
#include "multiply.h"

int multiply(int a, int b)
{
    return a*b;
}

float multiply(float a, float b)
{
    return a*b;
}

double multiply(double a, double b)
{
    return a*b;
}
```

UnittestProject/src/manager/coordinate.cpp
```c++
#pragma once

class Coordinate {
 private:      

 public:
    Coordinate(double lat, double lng);
    bool operator==(const Coordinate &other) const;
    bool operator!=(const Coordinate &other) const;
    void Offset(const Coordinate &other);
    double lat;
    double lng;
};
```

UnittestProject/src/manager/coordinate.cpp
```c++
#include <stdexcept>
#include <coordinate.hpp>

Coordinate::Coordinate(double lat, double lng) : lat(lat), lng(lng) {
    if (lat > 90.0 || lat < -90.0 || lng > 180.0 || lng < -180.0) {
        throw std::runtime_error("ERROR: Failed to parse coordinate coordinate. Value out of range");
    }
}

bool Coordinate::operator==(const Coordinate &other) const {
    return (lat == other.lat && lng == other.lng);
}

bool Coordinate::operator!=(const Coordinate &other) const {
    return !(*this == other);
}

void Coordinate::Offset(const Coordinate &other) {
    lat += other.lat;
    lng += other.lng;
}
```

## Unittest of Unittest Project
UnittestProject/unittests/tests/main.cpp
```c++
#include <gtest/gtest.h>

int main(int argc, char** argv)
{
    ::testing::InitGoogleTest(&argc, argv);
    return RUN_ALL_TESTS();
}
```


UnittestProject/unittests/tests/manager/CoordinateTests.cpp
```c++
#include <gtest/gtest.h>
#include <coordinate.hpp>

TEST(Coordinate, DoubleConstrutor) {
    Coordinate coordinate = Coordinate(-43.454,89.0454);
    EXPECT_DOUBLE_EQ(-43.454, coordinate.lat);
    EXPECT_DOUBLE_EQ(89.0454, coordinate.lng);
}

TEST(Coordinate, DoubleConstrutorOutOfRange) {

    EXPECT_THROW({
        Coordinate coordinate = Coordinate(90.100,50.0);    
    }, std::runtime_error);    

    EXPECT_THROW({
        Coordinate coordinate = Coordinate(-90.1,50.0);    
    }, std::runtime_error);

    EXPECT_THROW({
        Coordinate coordinate = Coordinate(45.0,180.1);    
    }, std::runtime_error); 

    EXPECT_THROW({
        Coordinate coordinate = Coordinate(45.0,-180.1);    
    }, std::runtime_error); 
}

TEST(Coordinate, EqualOverload) {
    Coordinate a = Coordinate(10.1,-34.2);
    Coordinate b = Coordinate(10.1,-34.2);    
    Coordinate c = Coordinate(10.1,34.2);
    EXPECT_TRUE(a == b);
    EXPECT_FALSE(a == c);
}

TEST(Coordinate, NotEqualOverload) {
    Coordinate a = Coordinate(-48.0,90.0);
    Coordinate b = Coordinate(-48.0,90.0);
    Coordinate c = Coordinate(10.1,34.2);
    EXPECT_FALSE(a != b);   
    EXPECT_TRUE(a != c);
}

TEST(Coordinate, OffsetValid) {
    Coordinate a = Coordinate(10.0,-10.0);
    Coordinate b = Coordinate(0.1, 0.2);

    a.Offset(b);
    EXPECT_DOUBLE_EQ(10.1, a.lat);
    EXPECT_DOUBLE_EQ(-9.8, a.lng);    
}
```

UnittestProject/unittests/tests/manager/ManagerTestSuite.cpp
```c++
#include <multiply.h>
#include <gtest/gtest.h>

TEST(MultiplyTests, TestIntegerOne_One)
{
    const auto expected = 1;
    const auto actual = multiply(1, 1);
    ASSERT_EQ(expected, actual);
}

TEST(MultiplyTests, TestIntegerZero_Zero)
{
    const auto expected = 0;
    const auto actual = multiply(0, 0);
    ASSERT_EQ(expected, actual);
}

TEST(MultiplyTests, TestIntegerZero_One)
{
    const auto expected = 0;
    const auto actual = multiply(0, 1);
    ASSERT_EQ(actual, expected);
}
```

<details>
<summary><b>Specific directories For Getting Code Coverage Using CMake :point_left:</b></summary>

```
dieptt3@DESKTOP-BF5GK0T:~/Developments/UnittestProject$ tree -L 2
.
├── CMakeLists.txt
├── README.md
├── build
│   ├── CMakeCache.txt
│   ├── CMakeFiles
│   ├── Makefile
│   ├── cmake_install.cmake
│   ├── final.cov
│   ├── init.cov
│   ├── report
│   ├── run.cov
│   └── unittests
├── get_codecoverage_unittest.sh
├── script
│   ├── CMakeLists.txt
│   └── get_codecoverage_unittest.sh
├── src
│   ├── CMakeLists.txt
│   ├── main.cpp
│   └── manager
├── test.sh
├── unittest_cov
│   └── home
└── unittests
    ├── CMakeFiles
    ├── CMakeLists.txt
    ├── Makefile
    ├── cmake_install.cmake
    └── tests

12 directories, 17 files
```


```
dieptt3@DESKTOP-BF5GK0T:~/Developments/UnittestProject$ tree -L 3
.
├── CMakeLists.txt
├── README.md
├── build
│   ├── CMakeCache.txt
│   ├── CMakeFiles
│   │   ├── 3.25.2
│   │   ├── CMakeDirectoryInformation.cmake
│   │   ├── CMakeError.log
│   │   ├── CMakeOutput.log
│   │   ├── CMakeScratch
│   │   ├── Makefile.cmake
│   │   ├── Makefile2
│   │   ├── TargetDirectories.txt
│   │   ├── cmake.check_cache
│   │   ├── pkgRedirects
│   │   └── progress.marks
│   ├── Makefile
│   ├── cmake_install.cmake
│   ├── final.cov
│   ├── init.cov
│   ├── report
│   │   ├── amber.png
│   │   ├── emerald.png
│   │   ├── gcov.css
│   │   ├── glass.png
│   │   ├── index-sort-l.html
│   │   ├── index.html
│   │   ├── manager
│   │   ├── ruby.png
│   │   ├── snow.png
│   │   └── updown.png
│   ├── run.cov
│   └── unittests
│       ├── CMakeFiles
│       ├── Makefile
│       ├── cmake_install.cmake
│       └── test-unittest
├── get_codecoverage_unittest.sh
├── script
│   ├── CMakeLists.txt
│   └── get_codecoverage_unittest.sh
├── src
│   ├── CMakeLists.txt
│   ├── main.cpp
│   └── manager
│       ├── multiply.cpp
│       └── multiply.h
├── test.sh
├── unittest_cov
│   └── home
│       └── dieptt3
└── unittests
    ├── CMakeFiles
    │   ├── CMakeDirectoryInformation.cmake
    │   ├── progress.marks
    │   └── test_unittest_bin.dir
    ├── CMakeLists.txt
    ├── Makefile
    ├── cmake_install.cmake
    └── tests
        ├── main.cpp
        └── manager

20 directories, 42 files
```

</details>