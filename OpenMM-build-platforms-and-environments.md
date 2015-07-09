### Linux
* 64-bit CentOS 6.5
* clang 3.4
* for zip installers include Python source distribution (make PythonSdist)
* for conda installers include Python 2.7 and 3.3 versions (what about 3.4?)
* CUDA 7.0
* OpenCL should be linked against AMD APP SDK 2.9.1, *not* NVIDIA OpenCL

### Mac
* OS X 10.9
* Apple's version of clang (included with Xcode)
* for zip installers include Python source distribution (make PythonSdist)
* for conda installers include Python 2.7 and 3.3 versions (what about 3.4?)
* CUDA 7.0

### Win
* 64-bit binaries compiled with VS2010
* for zip installers include 64 bit Python 3.3 binary distribution (make PythonBdist)
* for conda installers include 64 bit Python 3.3 version
* CUDA 7.0
* OpenCL should be linked against AMD APP SDK 2.9.1, *not* NVIDIA OpenCL
