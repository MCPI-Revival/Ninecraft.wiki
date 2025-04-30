# Getting The Dependencies
To compile Ninecraft, you'll need either MinGW(i686), LLVM-MinGW(i686), or the Visual Studio 2022 Build Tools. CMake, Python and Git are also required. 
<br>
<br>
Here are some useful links:
<br>
[Git](https://git-scm.com/downloads/win)
<br>
[Pyhon](https://www.python.org/downloads/)
<br>
[MinGW](https://github.com/niXman/mingw-builds-binaries/releases)
<br>
[LLVM-MinGW](https://github.com/mstorsjo/llvm-mingw/releases)
<br>
[CMake](https://cmake.org/download/)
<br>
[Visual Studio 2022 Build Tools](https://visualstudio.microsoft.com/downloads/)
# Required Actions
- After installing python, jinja2 must be installed with the following command:
```
pip install jinja2
```
- If you are using MinGW or LLVM-MinGW make sure you've added the path of the extracted archives to your Path environmental variable
# Source Code Download
To download the source code you need to run the following command:
```
git clone http://github.com/MCPI-Revival/Ninecraft --recursive
```
# Compilation
- Open a command line windows in the directory of the downloaded source code or use the `cd` command to change the directory in an existing command line window
- If you are using MinGW or LLVM-MinGW run the following command:
```
.\compile.bat
```
- If you are using the Visual Studio 2022 Build Tools run the following command:
```
.\compile-msvc.bat
```
# Final Notes
After the compilation has successfully finished you'll be able to run the executable with one of the following commands:


- For MinGW or LLVM-MinGW:
```
.\build-win32\ninecraft\ninecraft.exe
```
- For Visual Studio 2022 Build Tools:
```
.\build-win32\ninecraft\Debug\ninecraft.exe
```
To play the game you need to extract the x86 apk file of your desired version in the directory that you are running the game from

