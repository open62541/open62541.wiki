open62541 is platform independent. The main library does not depend on any C libraries (also POSIX standard libraries). The platform-specific functionality is provided by exchangeable plugins.

All CPU architectures are supported out-of-the-box. A warning is generated when the endianness could not be detected and a slow fallback for encoding of integers is used.

So far, we no platform is known where a serious porting effort failed.
The following is a list of platforms where a successful port has been made known.
On some platforms, we use continuous integration for a full test of every commit.

| Platform          | Successfully ported (0.2 branch) | Continuous Integration | Comments       |
|-------------------|----------------------------------|------------------------|----------------|
| Linux/BSD (GCC)   | :heavy_check_mark:               | :heavy_check_mark:     |                |
| Linux/BSD (Clang) | :heavy_check_mark:               | :heavy_check_mark:     |                |
| Windows (MinGW)   | :heavy_check_mark:               | :heavy_check_mark:     |                |
| Windows (VS)      | :heavy_check_mark:               | :heavy_check_mark:     | Compiled as C++ support down to at least VS2008               |
| QNX               | :heavy_check_mark:               |                        |                |