<details>
<summary><b>Table of Contents :point_left:</b></summary>
<!-- MarkdownTOC -->

1. [x] [Displays an indented directory tree](#displays-an-indented-directory-tree)
1. [x] [Script could be run to get Code Coverage report](#script-could-be-run-to-get-code-coverage-report)
   1. [x] [Capture from Webcam](#Capture-from-webcam)
   1. [ ] [RTSP Streaming ERROR Updating](#RTSP-Streaming-ERROR-Updating)
</details>

## Displays an indented directory tree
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

## Script could be run to get Code Coverage report
```bash
#!/bin/bash

UT_TARGET=test_unittest_bin
UT_FILE=test-unittest
start=$(date +%s.%N)

rm -rf build && rm -rf unittest_cov
mkdir build && cd build && cmake -D BUILD_UT=On -D GCOV_LIB=/usr/lib/gcc/x86_64-linux-gnu/9/libgcov.a -D ENABLE_CODE_COVERAGE=TRUE .. && echo -e '\n' && \
make test_unittest_bin && cd .. && GCOV_PREFIX=unittest_cov ./build/unittests/test-unittest && echo -e '\n' && \
cp -r ${PWD}/unittest_cov/home/dieptt3/Developments/UnittestProject/build/unittests ${PWD}/build

lcov --gcov-tool gcov-9 -i -c -o build/init.cov -d ${PWD}/build/ --include '*/src/*' --exclude '*/test/*'
lcov --gcov-tool gcov-9 -c -o build/run.cov -d ${PWD}/build/ --include '*/src/*' --exclude '*/test/*'
lcov --gcov-tool gcov-9 -o build/final.cov -a ${PWD}/build/init.cov -a ${PWD}/build/run.cov

genhtml --rc genhtml_med_limit=80 --no-function-coverage --no-branch-coverage --highlight --legend ${PWD}/build/final.cov -o ${PWD}/build/report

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