### Dev environment (could use other tools).
1. Install Git client, GitHub for Windows: http://windows.github.com/
2. Install Visual Studio 2013 Community: https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx
3. Install Qt 5.x for Windows 32-bit (MSVC 2013, OpenGL), including QtCreator: http://www.qt.io/download-open-source/

### Get source from Git
1. Start Git Shell (as Git Bash for example).
2. In a `<BUILDDIR>` directory get the branch `master`: `git clone https://github.com/jrosener/digitalscratch.git -b master`

### Prepare project in Qt Creator
1. Start Qt Creator
2. Load project `libdigitalscratch` cloned with git (in `<BUILDDIR>\digitalscratch\libdigitalscratch`).
3. Use the build kit based on Visual Studio 2013 compiler.
4. For both Debug and Relase build configuration, set the output directory to `<BUILDDIR>\digitalscratch\libdigitalscratch`.
5. Load project `digitalscratch` cloned from git (in `<BUILDDIR>\digitalscratch\digitalscratch`).
6. For both Debug and Relase build configuration, set the output directory to `<BUILDDIR>\digitalscratch\digitalscratch`.

### Build in Qt Creator
1. _Run qmake_ and _Build_ on `libdigitalscratch` project.
2. _Run qmake_ and _Build_ on `digitalscratch` project.

### Build tests in Qt Creator
1. Add a `Test` build configuration based on Debug for the `libdigitalscratch` project. Add this additional arguments in the `Qmake Build steps` section: `CONFIG+=test`. Then _Run qmake_ and _Build_ on `libdigitalscratch` project.
2. Same for the `digitalscratch` project but with the argument: `CONFIG+=test-no_device_test`

### Remarks
All library dependencies are pre compiled for Windows 32 bits. You could find them in `<BUILDDIR>\digitalscratch\win-external`.  
Dll files are automatically copied to the output directory containing `digitalscratch.exe`.

### Create the installation package (MSI)
1. Install Wix toolset: http://wixtoolset.org/
2. Open `cmd` in `<BUILDIR>\windows`: `generate_digital_scratch_msi.bat <version_3_digits> <output_msi_file>`

The script will:
 * change version
 * compile both `libdigitalscratch` and `digitalscratch`
 * package everything in an MSI installer file

### Next step
After building you should now setup the Jack environment and then launch DigitalScratch. This is described here: [[Run DigitalScratch on Windows|Run-DigitalScratch-on-Windows]].