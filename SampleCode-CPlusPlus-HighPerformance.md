

### Replace switch case if there are many case by using std::map and typedef function pointer

#### Before
```c++
auto main () -> int {
    int key = 1, value = 1;

    while (key < 3) {
        switch (key) {


        key++;
        value++;
    }
    return 0;
}
```

#### After
```c++
#include <iostream>
#include <map>
#include <cstdint>
#include <cmath>

typedef int (*FunctionGroup)(const int& value);

enum class KeyFunction : std::uint32_t {
    One = 1,
    Two,
    Three,
    Four,
    Five
};

int ElementFunction1(const int& value) {
    int a = value;
    std::cerr << "a: " << a << std::endl;
    return 0;
}

int ElementFunction2(const int& value) {
    int a = value;
    a = std::pow(a, 10);
    std::cerr << "a: " << a << std::endl;
    return 0;
}

std::map<std::uint32_t, FunctionGroup> FuntionMapping = {
    {static_cast<std::uint32_t>(KeyFunction::One), ElementFunction1},
    {static_cast<std::uint32_t>(KeyFunction::Two), ElementFunction2}
};

auto main () -> int {
    int key = 1, value = 1;

    while (key < 3) {
        FuntionMapping[key](value);

        key++;
        value++;
    }
    return 0;
}
```