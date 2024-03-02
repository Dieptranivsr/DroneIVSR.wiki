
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
