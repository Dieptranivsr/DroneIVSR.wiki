
> In CMake, PUBLIC (for everyone) = INTERFACE (for the other) + PRIVATE (for me)

### Rule of thumb for visibility settings
> When working out which visibility settings to use for the properties of your targets you can refer to the following table:

<div class="block-language-tx"><table>
<thead>
<tr>
<th>Who need ?</th>
<th style="text-align:center" colspan="2">Long Cell</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Target</strong></td>
<td style="text-align:center"><strong>YES</strong></td>
<td style="text-align:center"><strong>NO</strong></td>
</tr>
<tr>
<td><strong>YES</strong></td>
<td style="text-align:center">PUBLIC</td>
<td style="text-align:center">PRIVATE</td>
</tr>
<tr>
<td><strong>NO</strong></td>
<td style="text-align:center">INTERFACE</td>
<td style="text-align:center">N/A</td>
</tr>
</tbody>
</table>
</div>

### The internal dependency tree
> You can visualize the dependencies between the targets in your project with Graphviz:
```
$ cd build
$ cmake --graphviz=project.dot ..
$ dot -T svg project.dot -o project.svg
```

![image](https://github.com/Dieptranivsr/DroneIVSR/assets/69444682/1adf6712-eba5-46c0-a4aa-c1a7a6f35e52)

The dependencies between targets in the cellular automata project.

Go to page. Link https://www.boost.org/users/history/version_1_82_0.html

```shell
dieptt@DESKTOP-BF5GK0T:~/Libs/boost-dev$ wget https://boostorg.jfrog.io/artifactory/main/release/1.82.0/source/boost_1_82_0.tar.bz2
dieptt@DESKTOP-BF5GK0T:~/Libs/boost-dev$ tar --bzip2 -xf boost_1_82_0.tar.bz2
dieptt@DESKTOP-BF5GK0T:~/Libs/boost-dev$ cd boost_1_82_0/
dieptt@DESKTOP-BF5GK0T:~/Libs/boost-dev/boost_1_82_0$ ./bootstrap.sh
dieptt@DESKTOP-BF5GK0T:~/Libs/boost-dev/boost_1_82_0$ sudo ./b2 install --prefix=/usr/local/
dieptt@DESKTOP-BF5GK0T:~/Libs/boost-dev/boost_1_82_0$ cat /usr/local/include/boost/version.hpp | grep "BOOST_LIB_VERSION"
//  BOOST_LIB_VERSION must be defined to be the same as BOOST_VERSION
#define BOOST_LIB_VERSION "1_82"
```

```shell
dieptt@DESKTOP-BF5GK0T:~/Libs/testLibs/testBoostLibs$ tree -L 4
.
├── CMakeLists.txt
├── boost_ex.cpp
└── boost_filesystem.cpp
```

#### boost_ex.cpp
```c++
#include <iostream>
#include <boost/multiprecision/cpp_int.hpp>

using namespace boost::multiprecision;

int main()
{
    long long num1 = 1523844560192817464;
    long long num2= 598274671729184766;
    int128_t result = (int128_t) num1 * num2;
    std::cout << "The product of the two integers is:" << "\n" << result << std::endl;
    return 0;
}
```

#### boost_filesystem.cpp
```c++
#include <iostream>
#include <boost/filesystem.hpp>

namespace fs = boost::filesystem;

int main() {
    // Get the current working directory
    fs::path cwd = fs::current_path();

    // Print the path to stdout
    std::cout << "generic: " << cwd.generic_string() << '\n';
    std::cout << "native: " << cwd.string() << '\n';
    std::cout << "quoted: " << cwd << '\n';
    std::cout << "Components: \n";
    for (const auto& dir : cwd) {
        std::cout <<'[' <<dir.string() << ']'; // each part
    }
    std::cout << '\n';
    return 0;
}
```

#### CMakeLists.txt
```cmake
cmake_policy(SET CMP0048 NEW)

project(vehicle_signal VERSION 1.0.0 LANGUAGES CXX)

cmake_minimum_required(VERSION 3.16)

set(CMAKE_CXX_STANDARD 17)

# Boost
find_package( Boost 1.82 COMPONENTS program_options system thread log filesystem REQUIRED )

include_directories( ${Boost_INCLUDE_DIR} )

include_directories("${CMAKE_CURRENT_SOURCE_DIR}")

set(SOURCES
    #boost_ex.cpp
    boost_filesystem.cpp
)

add_executable(boost_test
    ${SOURCES})

#target_link_libraries(boost_test
#    LINK_PUBLIC ${Boost_LIBRARIES}
#)

target_link_libraries(boost_test
    PUBLIC
        Boost::program_options
        Boost::filesystem
)

# https://cmake.org/cmake/help/latest/prop_gbl/CMAKE_CXX_KNOWN_FEATURES.html
target_compile_features(boost_test
    PRIVATE
        cxx_std_17
)
```