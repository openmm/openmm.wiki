(Yuhang(Steven) Wang; 09-25-2016)

### Building environment
- OS: Windows 8.1 (64-bit)
- Visual Studio: 2013 (Community)
- CUDA Toolkit: 7.5
- Swig: 3.0.5
- Doxygen: 1.8.12
- CMake: 3.6.2
- FFTW: 3.3.5
- Miniconda: 3.5

### Steps
1. Install the prerequisite software in the following order:
   - Visual Studio 2013 (Community).

     Note: CUDA 7.5 only has support for Visual Studio up to version 2013 (a.k.a. Visual Studio 12.0)
     To get the 2013 edition, you have to register 
     a **Visual Studio Dev Essential** account at 
     https://www.visualstudio.com/vs/older-downloads .
     Once logged in, you have to click the **Downloads** 
     tab next to the **Benefits** tab at the top
     of the webpage. Type "Visual Studio 2013"
     in the search box, and the first result
     "Visual Studio 2013 Update 5" is what you need.

   - CUDA Toolkit 7.5
     note: NVIDIA no longer distribute GPU Computing SDK.
     This toolkit is everything you need.
   - CMake
   - Doxygen
   - Swig
   - FFTW (needed for the OpenMM CPU platform)
   - Miniconda 3.5
     Note: OpenMM only works with Python 3.3 and 3.4.
     Once installed, do the following
     
     ```
     conda create -n py34 python=3.4
     ```

     You can later switch to Python 3.4
     in a MinGW or MSYS2 terminal by
     ```
     source activate py34
     ```
     I couldn't get `activate py34` in PowerShell.

2. Put the software installation into the system path
   so that in later steps,
   CMake can find them automatically.

   Once compiled, add the bin folder of these softwares
   to your windows PATH at the Windows
   **System Properties** window (search for 
   "Edit the system environment variable" in the
   windows search bar).
   Then click "Environment Variable" button
   and the bottom **System variables** section,
   look for **Path** variable and click the **Edit**
   button. 
   Tip: copy the string into a text editor
   and copy back after editing. 
   Then click the **OK** button.


3.  Open (double click) the **cmake-gui.exe**
    file in the CMake bin folder.
    Fill in the first two boxes:
       - Where is the source code
       - Where to build the binaries

4. Then click **Configure** button and choose
    **Visual Studio 12 2013 Win64**. 
    Also choose **Use default native compilers**.
    Note: it is important to choose **Win64**
    because Nvidia only distribute the 64-bit
    version of CUDA toolkit nowadays. 
    OpenMM only supports Visual Studio as building
    environment. Don't try MinGW or others. It won't work.
    You will get weird errors like "IDE_*" flag not found
    from some lines in the OpenMM C++ source code
    during compilation.

    Don't worry about **CUDA_SDK_ROOT_DIR** variable
    since the CUDA toolkit 7.5 has everything.

4. Change the value of **CMAKE_INSTALL_PREFIX** 
   to a directory path not in the **C** drive,
   otherwise there will be a permission issue 
   later on.
   Unselect **OPENMM_BUILD_OPENCL_XXX** options,
   since I only need the CUDA and CPU platforms.
   Also change the value of
   **PYTHON_EXECUTABLE** to something like
   `D:/install/Miniconda/envs/py34/python.exe`.
   This will let OpenMM use the Python 3.4 under
   the `py34` environment I created earlier.

5. Click **Configure** again to update the options
   then click **Generate** to generate the 
   Visual Studio make files in the build folder.

6. Open the **OpenMM.sln** file and change 
   **Debug** to **Release** in the 
   shortcut bar under the menu bar of 
   Visual Studio.

7. Click `BUILD > Build Solution`. 
   It took a while to finish.
   In the end, I got 131 warnings, 0 errors.
   The build result is 
   ```
   Build: 193 succeeded, 0 failed, 0 up-to-date, 12 skipped
   ```

8. Right click **INSTALL** in the **Solution Explorer**
   panel and choose **Build**.
   
   ```
   Build: 4 succeeded, 0 failed, 190 up-to-date, 0 skipped
   ```

9. Right click **PythonInstall** in the **Solution
   Explorer** panel and choose **Build**.
   Note: It is better to set some global variables
   before clicking doing PythongInstall.
   I have to set the following global variables:
   ```
   OPENMM_INCLUDE_PATH: D:\install\openmm\cuda\x64\include
   OPENMM_LIB_PATH: D:\install\openmm\cuda\x64\lib
   OPENMM_PLUGINI_DIR: D:\install\openmm\cuda\x64\lib\plugins
   ```
   I also appended the following paths to the **Path** environment variable:
   ```
   D:\install\openmm\cpu\x64\lib
   D:\install\openmm\cuda\x64\lib\plugins
   D:\install\fftw\3.3.5\x64
   ```
   ```
   Build: 2 succeeded, 0 failed, 2 up-to-date, 0 skipped
   ```
   One of the message on the screen is:
   ```
   byte-compiling D:\install\Miniconda\envs\py34\Lib\site-packages\simtk\openmm\version.py to version.cpython-34.pyc
   ```
   which tells me that the OpenMM Python package is installed at ` D:\install\Miniconda\envs\py34\Lib\site-packages\simtk`.

10. Right click **RUN_TESTS** and select **Build**
    to start the testing.

    ```
    Build: 1 succeeded, 0 failed, 1 up-to-date, 0 skipped
    ```
