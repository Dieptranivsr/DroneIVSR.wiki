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

![image](https://github.com/Dieptranivsr/DroneIVSR/assets/69444682/93997499-66df-44ab-ba6b-abf33ec2f728)
![image](https://github.com/Dieptranivsr/DroneIVSR/assets/69444682/0797e7be-5e2d-4f7a-a067-1a60f5c2d2ae)
![image](https://github.com/Dieptranivsr/DroneIVSR/assets/69444682/5c2ddfa4-6e66-4d66-9f4e-d8193eb8e3a7)
![image](https://github.com/Dieptranivsr/DroneIVSR/assets/69444682/06a188b2-062b-4e74-a3df-ee63b712efb2)
![image](https://github.com/Dieptranivsr/DroneIVSR/assets/69444682/a8ca45af-6bb5-44aa-bf34-488f24dd49a7)
![image](https://github.com/Dieptranivsr/DroneIVSR/assets/69444682/ce7bec62-0fea-4757-8709-8ec41fec3e70)


## Displays an indented directory tree
```shell
dieptt3@DESKTOP-BF5GK0T:~/Developments/UnittestProject$ tree -L 4
.
├── CMakeLists.txt
├── README.md
├── get_codecoverage_report.sh
├── src
│   ├── CMakeLists.txt
│   ├── common
│   │   ├── canonicalpath.cpp
│   │   └── canonicalpath.h
│   ├── main.cpp
│   └── manager
│       ├── coordinate.cpp
│       ├── coordinate.hpp
│       ├── multiply.cpp
│       └── multiply.h
└── unittests
    ├── CMakeLists.txt
    └── tests
        ├── common
        │   └── canonicalpath_tests.cpp
        ├── main.cpp
        └── manager
            ├── CoordinateTests.cpp
            └── ManagerTestSuite.cpp

7 directories, 16 files
```

## Script could be run to get Code Coverage report
```bash
#!/bin/bash

UT_TARGET=test_unittest_bin
UT_FILE=test-unittest
start=$(date +%s.%N)

function check_prerequisites {
    if ! hash lcov 2> /dev/null; then
        echo -e "Please install lcov first: 'sudo apt-get install lcov'"
        exit 1
    else
        lcov -v && gcov -v
    fi
}

check_prerequisites

# Build and Run test on Ubuntu
rm -rf build unittest_cov local
mkdir build && cd build && cmake -D BUILD_UT=On -D GCOV_LIB=/usr/lib/gcc/x86_64-linux-gnu/9/libgcov.a -D ENABLE_CODE_COVERAGE=TRUE .. && echo -e '\n' && \
echo "Building ..." && make test_unittest_bin && echo -e '\n' && \
cd .. && GCOV_PREFIX=build/unittest_cov ./build/unittests/test-unittest && echo -e '\n' && \
echo "DEBUG ==> Pulling out data to analyze" && cp -r ${PWD}/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests ${PWD}/build

if [ $? -ne 0 ]; then
    echo -e '\n'
    echo "[----------] Failed"
    exit 0
fi

## gen branch cov
echo "Looks good, generating coverage info..."
lcov --rc lcov_branch_coverage=1 --gcov-tool gcov-9 -i -c -o build/init.cov -d ${PWD}/build/ --include '*/src/*' --exclude '*/test/*'
lcov --rc lcov_branch_coverage=1 --gcov-tool gcov-9 -c -o build/run.cov -d ${PWD}/build/ --include '*/src/*' --exclude '*/test/*'
lcov --rc lcov_branch_coverage=1 --gcov-tool gcov-9 -o build/final.cov -a ${PWD}/build/init.cov -a ${PWD}/build/run.cov

genhtml --rc genhtml_med_limit=80 --function-coverage --branch-coverage --highlight --legend ${PWD}/build/final.cov -o ${PWD}/build/report

echo "Coverage report: ${PWD}/build/report/index.html"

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
    ${CMAKE_CURRENT_SOURCE_DIR}/common/canonicalpath.cpp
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
    $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/common>
    $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/manager>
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
    ${CMAKE_CURRENT_SOURCE_DIR}/../src/common/canonicalpath.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/../src/manager/coordinate.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/../src/manager/multiply.cpp
    #${CMAKE_CURRENT_SOURCE_DIR}/../src/file1.cpp

    #${CMAKE_CURRENT_SOURCE_DIR}/common/*.cpp
    #${CMAKE_CURRENT_SOURCE_DIR}/mocks/*.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/tests/*.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/tests/common/*.cpp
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
    $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/../src/common>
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
UnittestProject/src/common/canonicalpath.h
```c++
std::string canonicalpath(const std::string &path);
```

UnittestProject/src/common/canonicalpath.cpp
```c++
#include <iostream>
#include <vector>
#include <regex>

#include <canonicalpath.h>

std::string canonicalpath(const std::string &path)
{
    if (path.length() <= 1)
        return path;

    std::string sep = path[0] == '/' ? "/" : "";

    std::vector<std::string> entries;
    std::smatch match;
    std::regex re("[^/]+");
    for (auto p = path; std::regex_search(p, match, re); p = match.suffix()) {
        if (match.str() == ".." && !entries.empty()
                && !(sep == "" && entries.back() == ".."))
            entries.pop_back();
        else
            entries.push_back(match.str());
    }

    std::string cpath;
    for (auto s: entries) {
        cpath += sep + s;
        sep = "/";
    }
    return cpath;
}
```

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

UnittestProject/unittests/tests/common/canonicalpath_tests.cpp
```c++
#include <gtest/gtest.h>

#include <canonicalpath.h>

TEST(canonicalTests, relativePath) {
    EXPECT_STREQ(canonicalpath("abc/de/").data(), "abc/de");
    EXPECT_STREQ(canonicalpath("abc/../de").data(), "de");
    EXPECT_STREQ(canonicalpath("../../abc").data(), "../../abc");
    EXPECT_STREQ(canonicalpath("abc/../../../de").data(), "../../de");
    EXPECT_STREQ(canonicalpath("abc/../de/../fgh").data(), "fgh");
}

TEST(canonicalTests, absolutePath) {
    EXPECT_STREQ(canonicalpath("/abc/de/").data(), "/abc/de");
    EXPECT_STREQ(canonicalpath("/abc/../de").data(), "/de");
    EXPECT_STREQ(canonicalpath("/../../abc").data(), "/abc");
    EXPECT_STREQ(canonicalpath("/abc/../../../de").data(), "/de");
    EXPECT_STREQ(canonicalpath("/abc/../de/../fgh").data(), "/fgh");
}

TEST(canonicalTests, boundaryCase) {
    EXPECT_STREQ(canonicalpath("").data(), "");
    EXPECT_STREQ(canonicalpath("/").data(), "/");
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

TEST(MultiplyTests, DISABLED_TestFloatValues)
{
    const auto expected = 1.1f;
    const auto actual = multiply(0.1f, 1.0f);
    ASSERT_EQ(actual, expected);
}

TEST(MultiplyTests, TestDoubleValues)
{
    const auto expected = 0.1;
    const auto actual = multiply(0.1, 1.0);
    ASSERT_EQ(actual, expected);
}
```

<details>
<summary><b>Log in Terminal when Getting Code Coverage Report :point_left:</b></summary>

```shell
dieptt3@DESKTOP-BF5GK0T:~/Developments/UnittestProject$ ./get_codecoverage_report.sh 
lcov: LCOV version 1.14
gcov (Ubuntu 9.4.0-1ubuntu1~20.04.2) 9.4.0
Copyright (C) 2019 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or 
FITNESS FOR A PARTICULAR PURPOSE.

-- The C compiler identification is GNU 9.4.0
-- The CXX compiler identification is GNU 9.4.0
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /usr/bin/cc - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Found GTest: /usr/lib/x86_64-linux-gnu/cmake/GTest/GTestConfig.cmake (found version "1.13.0")  
-- Building test_project unittest
-- Building test_unittest_bin
-- Enabling code coverage on all targets, CXX flags: -g;O0;-coverage;-ftest-coverage;-fprofile-arcs;-fprofile-abs-path;-nopipe;, LD flags: -coverage;-ftest-coverage;-fprofile-arcs;
-- Configuring done
-- Generating done
-- Build files have been written to: /home/dieptt3/Developments/UnittestProject/build


Building ...
[ 12%] Building CXX object unittests/CMakeFiles/test_unittest_bin.dir/__/src/common/canonicalpath.cpp.o
[ 25%] Building CXX object unittests/CMakeFiles/test_unittest_bin.dir/__/src/manager/coordinate.cpp.o
[ 37%] Building CXX object unittests/CMakeFiles/test_unittest_bin.dir/__/src/manager/multiply.cpp.o
[ 50%] Building CXX object unittests/CMakeFiles/test_unittest_bin.dir/tests/common/canonicalpath_tests.cpp.o
[ 62%] Building CXX object unittests/CMakeFiles/test_unittest_bin.dir/tests/main.cpp.o
[ 75%] Building CXX object unittests/CMakeFiles/test_unittest_bin.dir/tests/manager/CoordinateTests.cpp.o
[ 87%] Building CXX object unittests/CMakeFiles/test_unittest_bin.dir/tests/manager/ManagerTestSuite.cpp.o
[100%] Linking CXX executable test-unittest
[100%] Built target test_unittest_bin


[==========] Running 12 tests from 3 test suites.
[----------] Global test environment set-up.
[----------] 3 tests from canonicalTests
[ RUN      ] canonicalTests.relativePath
[       OK ] canonicalTests.relativePath (1 ms)
[ RUN      ] canonicalTests.absolutePath
[       OK ] canonicalTests.absolutePath (0 ms)
[ RUN      ] canonicalTests.boundaryCase
[       OK ] canonicalTests.boundaryCase (0 ms)
[----------] 3 tests from canonicalTests (2 ms total)

[----------] 5 tests from Coordinate
[ RUN      ] Coordinate.DoubleConstrutor
[       OK ] Coordinate.DoubleConstrutor (0 ms)
[ RUN      ] Coordinate.DoubleConstrutorOutOfRange
[       OK ] Coordinate.DoubleConstrutorOutOfRange (0 ms)
[ RUN      ] Coordinate.EqualOverload
[       OK ] Coordinate.EqualOverload (0 ms)
[ RUN      ] Coordinate.NotEqualOverload
[       OK ] Coordinate.NotEqualOverload (0 ms)
[ RUN      ] Coordinate.OffsetValid
[       OK ] Coordinate.OffsetValid (0 ms)
[----------] 5 tests from Coordinate (0 ms total)

[----------] 4 tests from MultiplyTests
[ RUN      ] MultiplyTests.TestIntegerOne_One
[       OK ] MultiplyTests.TestIntegerOne_One (0 ms)
[ RUN      ] MultiplyTests.TestIntegerZero_Zero
[       OK ] MultiplyTests.TestIntegerZero_Zero (0 ms)
[ RUN      ] MultiplyTests.TestIntegerZero_One
[       OK ] MultiplyTests.TestIntegerZero_One (0 ms)
[ DISABLED ] MultiplyTests.DISABLED_TestFloatValues
[ RUN      ] MultiplyTests.TestDoubleValues
[       OK ] MultiplyTests.TestDoubleValues (0 ms)
[----------] 4 tests from MultiplyTests (0 ms total)

[----------] Global test environment tear-down
[==========] 12 tests from 3 test suites ran. (3 ms total)
[  PASSED  ] 12 tests.

  YOU HAVE 1 DISABLED TEST



DEBUG ==> Pulling out data to analyze
Looks good, generating coverage info...
Capturing coverage data from /home/dieptt3/Developments/UnittestProject/build/
Found gcov version: 9.4.0
Using intermediate gcov format
Scanning /home/dieptt3/Developments/UnittestProject/build/ for .gcno files ...
Found 7 graph files in /home/dieptt3/Developments/UnittestProject/build/
Processing __/src/manager/multiply.cpp.gcno
Processing __/src/manager/coordinate.cpp.gcno
Processing __/src/common/canonicalpath.cpp.gcno
Processing tests/manager/ManagerTestSuite.cpp.gcno
Processing tests/manager/CoordinateTests.cpp.gcno
Processing tests/main.cpp.gcno
Processing tests/common/canonicalpath_tests.cpp.gcno
Excluded data for 71 files due to include/exclude options
Finished .info-file creation
Capturing coverage data from /home/dieptt3/Developments/UnittestProject/build/
Found gcov version: 9.4.0
Using intermediate gcov format
Scanning /home/dieptt3/Developments/UnittestProject/build/ for .gcda files ...
Found 14 data files in /home/dieptt3/Developments/UnittestProject/build/
Processing unittests/CMakeFiles/test_unittest_bin.dir/__/src/manager/coordinate.cpp.gcda
Processing unittests/CMakeFiles/test_unittest_bin.dir/__/src/manager/multiply.cpp.gcda
Processing unittests/CMakeFiles/test_unittest_bin.dir/__/src/common/canonicalpath.cpp.gcda
Processing unittests/CMakeFiles/test_unittest_bin.dir/tests/manager/ManagerTestSuite.cpp.gcda
Processing unittests/CMakeFiles/test_unittest_bin.dir/tests/manager/CoordinateTests.cpp.gcda
Processing unittests/CMakeFiles/test_unittest_bin.dir/tests/main.cpp.gcda
Processing unittests/CMakeFiles/test_unittest_bin.dir/tests/common/canonicalpath_tests.cpp.gcda
Processing unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/__/src/manager/coordinate.cpp.gcda
/home/dieptt3/Developments/UnittestProject/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/__/src/manager/coordinate.cpp.gcno:cannot open notes file
/home/dieptt3/Developments/UnittestProject/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/__/src/manager/coordinate.cpp.gcda:stamp mismatch with notes file
geninfo: WARNING: GCOV did not produce any data for /home/dieptt3/Developments/UnittestProject/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/__/src/manager/coordinate.cpp.gcda
Processing unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/__/src/manager/multiply.cpp.gcda
/home/dieptt3/Developments/UnittestProject/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/__/src/manager/multiply.cpp.gcno:cannot open notes file
/home/dieptt3/Developments/UnittestProject/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/__/src/manager/multiply.cpp.gcda:stamp mismatch with notes file
geninfo: WARNING: GCOV did not produce any data for /home/dieptt3/Developments/UnittestProject/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/__/src/manager/multiply.cpp.gcda
Processing unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/__/src/common/canonicalpath.cpp.gcda
/home/dieptt3/Developments/UnittestProject/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/__/src/common/canonicalpath.cpp.gcno:cannot open notes file
/home/dieptt3/Developments/UnittestProject/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/__/src/common/canonicalpath.cpp.gcda:stamp mismatch with notes file
geninfo: WARNING: GCOV did not produce any data for /home/dieptt3/Developments/UnittestProject/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/__/src/common/canonicalpath.cpp.gcda
Processing unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/tests/manager/ManagerTestSuite.cpp.gcda
/home/dieptt3/Developments/UnittestProject/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/tests/manager/ManagerTestSuite.cpp.gcno:cannot open notes file
/home/dieptt3/Developments/UnittestProject/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/tests/manager/ManagerTestSuite.cpp.gcda:stamp mismatch with notes file
geninfo: WARNING: GCOV did not produce any data for /home/dieptt3/Developments/UnittestProject/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/tests/manager/ManagerTestSuite.cpp.gcda
Processing unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/tests/manager/CoordinateTests.cpp.gcda
/home/dieptt3/Developments/UnittestProject/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/tests/manager/CoordinateTests.cpp.gcno:cannot open notes file
/home/dieptt3/Developments/UnittestProject/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/tests/manager/CoordinateTests.cpp.gcda:stamp mismatch with notes file
geninfo: WARNING: GCOV did not produce any data for /home/dieptt3/Developments/UnittestProject/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/tests/manager/CoordinateTests.cpp.gcda
Processing unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/tests/main.cpp.gcda
/home/dieptt3/Developments/UnittestProject/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/tests/main.cpp.gcno:cannot open notes file
/home/dieptt3/Developments/UnittestProject/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/tests/main.cpp.gcda:stamp mismatch with notes file
geninfo: WARNING: GCOV did not produce any data for /home/dieptt3/Developments/UnittestProject/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/tests/main.cpp.gcda
Processing unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/tests/common/canonicalpath_tests.cpp.gcda
/home/dieptt3/Developments/UnittestProject/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/tests/common/canonicalpath_tests.cpp.gcno:cannot open notes file
/home/dieptt3/Developments/UnittestProject/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/tests/common/canonicalpath_tests.cpp.gcda:stamp mismatch with notes file
geninfo: WARNING: GCOV did not produce any data for /home/dieptt3/Developments/UnittestProject/build/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests/CMakeFiles/test_unittest_bin.dir/tests/common/canonicalpath_tests.cpp.gcda
Excluded data for 71 files due to include/exclude options
Finished .info-file creation
Combining tracefiles.
Reading tracefile /home/dieptt3/Developments/UnittestProject/build/init.cov
Reading tracefile /home/dieptt3/Developments/UnittestProject/build/run.cov
Writing data to build/final.cov
Summary coverage rate:
  lines......: 94.3% (33 of 35 lines)
  functions..: 87.5% (7 of 8 functions)
  branches...: 71.9% (46 of 64 branches)
Reading data file /home/dieptt3/Developments/UnittestProject/build/final.cov
Found 3 entries.
Found common filename prefix "/home/dieptt3/Developments/UnittestProject/src"
Writing .css and .png files.
Generating output.
Processing file common/canonicalpath.cpp
Processing file manager/coordinate.cpp
Processing file manager/multiply.cpp
Writing directory view page.
Overall coverage rate:
  lines......: 94.3% (33 of 35 lines)
  functions..: 87.5% (7 of 8 functions)
  branches...: 71.9% (46 of 64 branches)
Coverage report: /home/dieptt3/Developments/UnittestProject/build/report/index.html


[================== Unittest Project ==================]
[----------] Time: 2023-10-29 16:46:20.126806
[----------] Total Execution Time: 16.5206303596 s
[----------] You could get lcov report files. 
[======================================================]
```
</details>


<details>
<summary><b>Specific directories For Getting Code Coverage Using CMake :point_left:</b></summary>

```shell
dieptt3@DESKTOP-BF5GK0T:~/Developments/UnittestProject$ tree -L 9
.
├── CMakeLists.txt
├── README.md
├── build
│   ├── CMakeCache.txt
│   ├── CMakeFiles
│   │   ├── 3.25.2
│   │   │   ├── CMakeCCompiler.cmake
│   │   │   ├── CMakeCXXCompiler.cmake
│   │   │   ├── CMakeDetermineCompilerABI_C.bin
│   │   │   ├── CMakeDetermineCompilerABI_CXX.bin
│   │   │   ├── CMakeSystem.cmake
│   │   │   ├── CompilerIdC
│   │   │   │   ├── CMakeCCompilerId.c
│   │   │   │   ├── a.out
│   │   │   │   └── tmp
│   │   │   └── CompilerIdCXX
│   │   │       ├── CMakeCXXCompilerId.cpp
│   │   │       ├── a.out
│   │   │       └── tmp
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
│   │   ├── common
│   │   │   ├── canonicalpath.cpp.func-sort-c.html
│   │   │   ├── canonicalpath.cpp.func.html
│   │   │   ├── canonicalpath.cpp.gcov.html
│   │   │   ├── index-sort-b.html
│   │   │   ├── index-sort-f.html
│   │   │   ├── index-sort-l.html
│   │   │   └── index.html
│   │   ├── emerald.png
│   │   ├── gcov.css
│   │   ├── glass.png
│   │   ├── index-sort-b.html
│   │   ├── index-sort-f.html
│   │   ├── index-sort-l.html
│   │   ├── index.html
│   │   ├── manager
│   │   │   ├── coordinate.cpp.func-sort-c.html
│   │   │   ├── coordinate.cpp.func.html
│   │   │   ├── coordinate.cpp.gcov.html
│   │   │   ├── index-sort-b.html
│   │   │   ├── index-sort-f.html
│   │   │   ├── index-sort-l.html
│   │   │   ├── index.html
│   │   │   ├── multiply.cpp.func-sort-c.html
│   │   │   ├── multiply.cpp.func.html
│   │   │   └── multiply.cpp.gcov.html
│   │   ├── ruby.png
│   │   ├── snow.png
│   │   └── updown.png
│   ├── run.cov
│   ├── unittest_cov
│   │   └── home
│   │       └── dieptt3
│   │           └── Developments
│   │               └── UnittestProject
│   │                   └── build
│   │                       └── unittests
│   │                           └── CMakeFiles
│   └── unittests
│       ├── CMakeFiles
│       │   ├── CMakeDirectoryInformation.cmake
│       │   ├── progress.marks
│       │   └── test_unittest_bin.dir
│       │       ├── DependInfo.cmake
│       │       ├── __
│       │       │   └── src
│       │       │       ├── common
│       │       │       │   ├── canonicalpath.cpp.gcda
│       │       │       │   ├── canonicalpath.cpp.gcno
│       │       │       │   ├── canonicalpath.cpp.o
│       │       │       │   └── canonicalpath.cpp.o.d
│       │       │       └── manager
│       │       │           ├── coordinate.cpp.gcda
│       │       │           ├── coordinate.cpp.gcno
│       │       │           ├── coordinate.cpp.o
│       │       │           ├── coordinate.cpp.o.d
│       │       │           ├── multiply.cpp.gcda
│       │       │           ├── multiply.cpp.gcno
│       │       │           ├── multiply.cpp.o
│       │       │           └── multiply.cpp.o.d
│       │       ├── build.make
│       │       ├── cmake_clean.cmake
│       │       ├── compiler_depend.make
│       │       ├── compiler_depend.ts
│       │       ├── depend.make
│       │       ├── flags.make
│       │       ├── link.txt
│       │       ├── progress.make
│       │       └── tests
│       │           ├── common
│       │           │   ├── canonicalpath_tests.cpp.gcda
│       │           │   ├── canonicalpath_tests.cpp.gcno
│       │           │   ├── canonicalpath_tests.cpp.o
│       │           │   └── canonicalpath_tests.cpp.o.d
│       │           ├── main.cpp.gcda
│       │           ├── main.cpp.gcno
│       │           ├── main.cpp.o
│       │           ├── main.cpp.o.d
│       │           └── manager
│       │               ├── CoordinateTests.cpp.gcda
│       │               ├── CoordinateTests.cpp.gcno
│       │               ├── CoordinateTests.cpp.o
│       │               ├── CoordinateTests.cpp.o.d
│       │               ├── ManagerTestSuite.cpp.gcda
│       │               ├── ManagerTestSuite.cpp.gcno
│       │               ├── ManagerTestSuite.cpp.o
│       │               └── ManagerTestSuite.cpp.o.d
│       ├── Makefile
│       ├── cmake_install.cmake
│       └── test-unittest
├── get_codecoverage_report.sh
├── src
│   ├── CMakeLists.txt
│   ├── common
│   │   ├── canonicalpath.cpp
│   │   └── canonicalpath.h
│   ├── main.cpp
│   └── manager
│       ├── coordinate.cpp
│       ├── coordinate.hpp
│       ├── multiply.cpp
│       └── multiply.h
└── unittests
    ├── CMakeLists.txt
    └── tests
        ├── common
        │   └── canonicalpath_tests.cpp
        ├── main.cpp
        └── manager
            ├── CoordinateTests.cpp
            └── ManagerTestSuite.cpp

37 directories, 109 files
```
</details>