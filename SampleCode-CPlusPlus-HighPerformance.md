# Some problems can happen
- [x] [Replace switch case if there are many case by using std::map and typedef function pointer](https://github.com/Dieptranivsr/DroneIVSR/wiki/SampleCode-CPlusPlus-HighPerformance#replace-switch-case-if-there-are-many-case-by-using-both-stdmap-and-typedef-function-pointer)
- [x] [Check whether file exists in given folder](https://github.com/Dieptranivsr/DroneIVSR/wiki/SampleCode-CPlusPlus-HighPerformance#check-whether-file-exists-in-given-folder)
   - [x] [Knowledge improvement refers to Regex](https://github.com/Dieptranivsr/DroneIVSR/wiki/SampleCode-CPlusPlus-HighPerformance#knowledge-improvement-refers-to-regex)
- [x] [Compare two vectors](https://github.com/Dieptranivsr/DroneIVSR/wiki/SampleCode-CPlusPlus-HighPerformance#compare-two-vectors)
- [x] [Error Code (File system)](https://github.com/Dieptranivsr/DroneIVSR/wiki/SampleCode-CPlusPlus-HighPerformance#error_code-in-filesystem)
   - [x] [Advantages and Features of filesystem](https://github.com/Dieptranivsr/DroneIVSR/wiki/SampleCode-CPlusPlus-HighPerformance#advantages-and-features-of-filesystem)
- [x] [Define Macro](https://github.com/Dieptranivsr/DroneIVSR/wiki/SampleCode-CPlusPlus-HighPerformance#define-macro)
- [ ] [Others](https://github.com/Dieptranivsr/DroneIVSR/wiki/SampleCode-CPlusPlus-HighPerformance#Others)
   - [x] [Dev Null (Shell script)](https://github.com/Dieptranivsr/DroneIVSR/wiki/SampleCode-CPlusPlus-HighPerformance#dev-null)

![image](https://github.com/Dieptranivsr/DroneIVSR/assets/69444682/0b038b0d-b7df-43d2-802c-5427ed97ebfd)


## Replace switch case if there are many case by using both std::map and typedef function pointer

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

// typedef int (*FunctionGroup)(const int& value);
using FunctionGroup = std::add_pointer_t<int(const int&)>;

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
## Check whether file exists in given folder
```c++
#include <iostream>
#include <string>
#include <regex>
#include <fstream>

std::string checkFileExist() {
    static const std::filesystem::path fullFolderPath{"/abc/def"};
    static const std::regex pattern("^(/abc/def/ghi.)([0-9]{3}[A-Z]{3})(.txt)$");
    //  |       ^           (/abc/def/ghi.) ([0-9]{3}[A-Z]{3})  (.txt)      $       |
    //  | Start of line     /abc/def/ghi.       XXX     AAA     .txt    End of line |
    //  |                                        ___      ___                       |
    //  |                                    X = 0,9  A = A,Z                       |

    std::string searchFile{};
    for (const auto& entry : std::filesystem::directory_iterator{fullFolderPath}) {
        auto tempPath = entry.path().string();
        if ((true == entry.is_regular_file()) &&
            (true == std::regex_match(tempPath.begin(), tempPath.end(), pattern))){
            searchFile = tempPath;
            break;
        }
    }
}
```
### Knowledge improvement refers to regex
![z5254971432629_6e5d8a56bb74941d1dd09e0653d602f9](https://github.com/Dieptranivsr/DroneIVSR/assets/69444682/82910bd5-4ccd-4fc7-a1d7-63a7d2c14d9b)

## Compare two vectors
```c++
#include <iostream>
#include <vector>
#include <array>
#include <algorithm>

constexpr auto MAX_SIZE = 1024;

auto function () -> int {
    std::array<int, MAX_SIZE + 1> array_1{1, 2, 3, ...};
    std::array<int, MAX_SIZE + 1> array_2{1, 2, 3, ...};

    if (false == std::equal(array_1.begin(), array_1.end(), array_2.data())) {
        std::cout << "The contents of both sequences differ.\n";
        std::copy(array_1.begin(), array_1.end(), array_2.data());
        std::cout << "Updating value for array_2.";
    } else {
        std::cout << "The contents of both sequences are equal.\n";
    }
    ...
    return 0;
}
```

### Dev Null
```txt
mọi thứ trong linux đều là file, ngay cả các standard input, output và error cũng đều là file.
Mỗi file đều có một cái định danh gì đó để có thể cầm nắm hay thao tác được đó là các file descriptor.
Một file descriptor được diễn đạt như một số nguyên dương, các chuẩn input, output 
và error cũng không phải ngoại lệ,

Còn `/dev/null' hoá ra là một device hay cũng là một file đặc biệt trong linux/unix
thường được dùng để chứa các dữ liệu rác từ các input stream khi chúng ta không muốn xử lý
hay muốn hiển thị nó, nói dễ hiểu hơn `/dev/null' giống như một Hố Đen có thể chứa tất cả
các dữ liệu được redirect tới nó.

Các toán tử `>' là các toán tử redirect từ luồng stream này sang luống stream khác.

như vậy `echo hello >/dev/null 2>&1' có ý nghĩa là

- `>/dev/null': redirect tất cả các standard output sang /dev/null . Tương đương cách viết `1>/dev/null'
- `2>&1': redirect tất cả các standard error sang standard output. Nhưng thời điểm này standard output 
đang trỏ tới `/dev/null' nên standard error sẽ redirect tới `/dev/null'
```

## error_code in filesystem
 > #include <filesystem>

 > #include <system_error>

 > bool std::filesystem::remove ( const std::filesystem::path& p, std::error_code& ec ) noexcept;

 > bool std::filesystem::create_directory ( const std::filesystem::path& p, std::error_code& ec ) noexcept;

 > void std::filesystem::copy( const std::filesystem::path& from, const std::filesystem::path& to, std::filesystem::copy_options options, std::error_code& ec );

### Advantages and Features of filesystem
Let’s explore some of the key features provided by the <filesystem> library:

 - Path Manipulation: The file system library introduces the std::filesystem::path class to represent file system paths. This class encapsulates the platform-specific path representation and provides an easy way to manipulate and inspect paths.
 - File and Directory Operations: The file system library includes functions to perform common file and directory operations such as creating, removing, renaming, and checking for the existence of files and directories.
 - Error Handling: The <filesystem> library provides exceptions to handle errors during file system operations. You can catch exceptions like std::filesystem::filesystem_error to gracefully handle failures.
 - Portable Code: One of the main advantages of using <filesystem> is the portability it brings to your code. Since it abstracts platform-specific details, you can write code that works consistently across different operating systems.

## Define Macro
```c++
#if !defined(INTERNATIONAL) && !defined(DEBUG)
    // neither defined - setup Crittercism
#else
    // one or both defined
#endif
```

```c++
#if defined(INTERNATIONAL) || !defined(DEBUG)
    // one or both defined
#else
    // neither defined - setup Crittercism
#endif
```
## Others