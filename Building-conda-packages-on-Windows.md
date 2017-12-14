Building installers for Windows is less automated than other platforms.  Builds are done in a VirtualBox VM created with Vagrant.  The scripts are contained in `devtools/packaging/scripts/windows`.  Follow these steps.

1. First look at the `prepare.ps1` script and make sure nothing in it needs to be updated.  For example, if we are updating to a new version of CUDA, the script will need to be updated to download and install the new version.

2. In a terminal window cd to the directory containing the files and type `vagrant up`.  This will cause Vagrant to build and launch the VM, which may take about half an hour.

3. Once it is done, launch VirtualBox, select the VM, and click "Show" to bring up a virtual screen for it.  All remaining steps will be done inside the VM.

4. Open a command window and checkout the conda recipes by typing

    ```
    "c:\Program Files\Git\bin\git.exe" clone https://github.com/omnia-md/conda-recipes.git
    ```

5. Open `conda-recipes\openmm\meta.yaml` in Notepad.  Find the line that specifies `skip: True` and change it to `False`.

6. Open `conda-recipes\openmm\bld.bat` in Notepad.  Find the line where CMake is invoked and add `-DCUDA_TOOLKIT_ROOT_DIR="C:/Program Files/NVIDIA GPU Computing Toolkit/CUDA/v9.0"` to it (specifying whatever CUDA version is being built against).

7. Build the recipe by typing

    ```
    C:\Miniconda3\Scripts\conda.exe build -c omnia --python 3.6 conda-recipes/openmm
    ```

   specifying whatever Python version to build against.  If you are building packages for multiple Python versions, repeat this for each one.

8. After conda finishes building, it will tell you the path to the package it just built.  Upload it by typing

    ```
    c:\Miniconda3\Scripts\anaconda.exe upload --user omnia --label rc ...
    ```

   where ... should be replaced by the path to the package.  If you are building a beta, the label should be `beta` instead of `rc`.