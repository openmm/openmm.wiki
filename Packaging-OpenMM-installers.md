# All Platforms
* First, build the libraries and docs:
```
make
make DoxygenApiDocs
make sphinxpdf
make install
```
* Copy over the following folders from the install directory: 
```
docs
examples
include
lib
licenses
```
Note that only `lib` is platform specific. All the others are identical for all platforms.

## Mac and Linux
* Add the `install.sh` script.
* Create a Python source distribution by typing `make PythonSdist`. That will create an archive (e.g. `OpenMM-6.2.0.tar.gz`) in `python/dist`. `tar -zcf` it and put the contents in a folder called `python`. This is also platform independent, so you only need to do it once.

## Windows
* Build the `PythonBdist` target to create a binary distribution. Rename it to `Python 3.3 API Installer.exe` and add it to the installer.

## Source Distribution
* Copy over the following files and folders from the repository: 
```
cmake_modules
CMakeLists.txt
docs-source
examples
libraries
olla
openmmapi
platforms
plugins
serialization
tests
wrappers
```
* Also add the `docs` folder from one of the other distributions, since that contains the actual built documentation.