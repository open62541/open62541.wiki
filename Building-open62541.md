To build the library you need [CMake](http://www.cmake.org/), [Python](https://www.python.org/) and [Python lxml](http://lxml.de/). Open the project with CMake to choose what to build. CMake allows multiple targets and configurations for the library, see the [Configuration options](https://github.com/acplt/open62541/wiki/Configuration-options) Page for a detailed list.

Below is a list of some Operating Systems and Compilers with a guide how to easy setup CMake, python and other stuff.

# Linux
## Debian

```bash
sudo apt-get install pkg-config
```
Follow Ubuntu's instructions
## Ubuntu
```bash
sudo apt-get install git build-essential gcc cmake python python-lxml
git clone https://github.com/acplt/open62541.git
cd open62541
mkdir build
cd build
cmake -DBUILD_EXAMPLESERVER=ON .. # generate the build scripts
make # creates executables in the build directory

# enable additional features
sudo apt-get install libexpat1-dev # for XML-encoding
sudo apt-get install liburcu-dev # for multithreading
sudo apt-get install check # for unit tests
sudo apt-get install graphviz doxygen # for documentation generation

# Alternatively create an Eclipse project:
# cmake -G "Eclipse CDT4 - Unix Makefiles" .. 

ccmake .. # to select features. Use "cmake-gui .." for more eye-candy
make
make test # unit tests
make doc # generate documentation
```

# Windows
## Windows (Visual Studio)
* Get and install Python 2.7.x or Python 3.2 (note that python 3.x version except python 3.2 have problems with python lxml extension): https://python.org/downloads
* Get and install CMake: http://www.cmake.org/cmake/resources/software.html
* Get and install Visual Studio 2015 Preview: https://www.visualstudio.com/downloads/visual-studio-2015-ctp-vs
* Download the open62541 sources (using git or as a zipfile from github)
* Open a command shell (cmd) with Administrator rights and run
```bash
<path-to-python>\Scripts\pip.exe install lxml
```
or
```bash
<path-to-python>\python -m pip install lxml
````

or download it from PyPI (Python Package Index) and install manually:

https://pypi.python.org/packages/3.2/l/lxml/lxml-3.3.5.win32-py3.2.exe#md5=65f2643dc8de8e7c8e2c4c37bb585fc7

* Open a command shell (cmd) and run
```bash
cd <path-to>\open62541
mkdir build
cd build
<path-to>\cmake.exe .. -G "Visual Studio 14 2015"
# Or use cmake-gui for a graphical user-interface
```
Then open "build\open62541.sln" in Visual Studio 2015 and build as usual

## Windows (MinGW)
* If you have installed MinGW not system wide but only with eclipse and a batch file, it is possible to integrate cmake into this Eclipse. Read more about this in the [Wikipage](https://github.com/acplt/open62541/wiki/Eclipse-CDT). You will only need python, lxml and cmake.
* Execute the same steps as in the Visual Studio case. But instead of installing Visual Studio, get and install MinGW:
   * Get the latest MinGW installer: http://sourceforge.net/projects/mingw/files/latest/download?source=files
   * Select following packages: mingw-developer-toolkit, mingw32-base, msys-base
   * After install, add C:\MinGW\bin; to the PATH environment variable ([[tutorial](http://stackoverflow.com/a/5733462)]) (assumed `C:\MinGW` is the installation directory of MinGW)
* Get and install Python 2.7.x (Python 3.x should work, too) and CMake: https://python.org/downloads, http://www.cmake.org/cmake/resources/software.html
* Download the open62541 sources (using git or as a zipfile from github)
* Open a command shell (cmd) with Administrator rights and run
```bash
<path-to-python>\Scripts\pip.exe install lxml
```
* If this wants to compile with VisualStudio download the right whl from http://www.lfd.uci.edu/~gohlke/pythonlibs/#lxml and install with adminstrator rights
```bash
<path-to-python>\Scripts\pip install lxml-x.x.x-cpxx-none-winxx.whl
```
* Then run the changed cmake command in the build folder 
```bash
cmake -DBUILD_EXAMPLESERVER=ON
# To build the executable of an exampleserver
<path-to>\cmake.exe .. -G "MinGW Makefiles"
# Or use cmake-gui for a graphical user-interface
# Then run (still in the build folder)
<path-to>\mingw32-make.exe
```
#### Install pkg-config (for CMake)
* Download http://win32builder.gnome.org/packages/3.6/pkg-config_0.28-1_win32.zip and unpack bin/pkg-config.exe to <MinGW-path>/bin
* Download http://ftp.gnome.org/pub/gnome/binaries/win32/glib/2.28/glib_2.28.8-1_win32.zip and unzip bin/libglib-2.0-0.dll to <MinGW-path>/bin
* Download http://ftp.gnome.org/pub/gnome/binaries/win32/dependencies/gettext-runtime_0.18.1.1-2_win32.zip and unzip bin/intl.dll to <MinGW-path>/bin

#### Optional: Get the *check* unit testing framework
* Download check from http://check.sourceforge.net/
* Open MinGW\msys\1.0\msys.bat
```bash
cd check-code
autoreconf --install
mount c:/<MinGW-path> /mingw
./configure --prefix=/mingw CC=mingw32-gcc
make
make install
```

# OS X
* Install [Xcode](https://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12)
* Install [Homebrew](http://brew.sh/)
* Install the following additional packages to get everything up and running

```
brew install cmake
brew install check
brew install libxml2
brew install userspace-rcu
brew install graphviz
brew install doxygen
brew install swig

pip install lxml
pip install sphinx
```

Follow Ubuntu instructions without the `apt-get` commands as these are taken care of by the above packages.