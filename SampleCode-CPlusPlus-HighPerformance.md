# Some problems can happen
- [x] :heavy_check_mark: [Replace switch case if there are many case by using std::map and typedef function pointer](https://github.com/Dieptranivsr/DroneIVSR/wiki/SampleCode-CPlusPlus-HighPerformance#replace-switch-case-if-there-are-many-case-by-using-stdmap-and-typedef-function-pointer)
- [ ] [Others](https://github.com/Dieptranivsr/DroneIVSR/wiki/SampleCode-CPlusPlus-HighPerformance#Others)

## Replace switch case if there are many case by using std::map and typedef function pointer

### Before
```c++
#include <iostream>
#include <cmath>

auto main () -> int {
    int key = 1, value = 1;
    int a = 0;

    while (key < 3) {
        switch (key) {
            case 0:
            case 1:
                a = value;
                std::cerr << "a: " << a << std::endl;
                break;
            case 2:
                a = std::pow(value, 10);
                std::cerr << "a: " << a << std::endl;
                break;
            default:
                // do something
                break;
        }

        key++;
        value++;
    }
    return 0;
}
```

### After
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

## Others