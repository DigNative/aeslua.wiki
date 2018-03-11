1. Open a Windows command line in the root folder of the cloned Git repository.
2. Ensure that `mingw32-make` is in the `PATH` or extend the `PATH` temporarily, e.g.:
```
set PATH=%PATH%;C:\apps\MinGW\bin
```
3. Change working dir to `lib\LuaBitOp-1.0.2` and build the LuaBitOp library:
```
cd lib\LuaBitOp-1.0.2
mingw32-make -f Makefile.mingw
```
4. The `bit.dll` should now be available in the `lib\LuaBitOp-1.0.2` folder.