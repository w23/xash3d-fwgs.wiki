# Oh boy

## Get stuff
### Half-Life game data
You need to e.g. install Steam WON version or something. Older/original GoldSrc one, not newer Source one.

### SDL2
1. Get `(Visual C++ 32/64-bit)` SDL2 from https://www.libsdl.org/download-2.0.php. Example: `SDL2-devel-2.0.14-VC.zip`
2. Unpack it somewhere. Example: `C:\SDK\SDL2-2.0.14`

### Xash3D-FWGS engine
(assumes that you're in Git Bash shell)
```
git clone https://github.com/w23/xash3d-fwgs
cd xash3d-fwgs
git submodule update --init --recursive
cd ..
```

### HLSDK-Xash3D
```
git clone https://github.com/FWGS/hlsdk-xash3d
```

### Xash-extras (optional)
```
git clone https://github.com/FWGS/xash-extras
```

## Build things
### Build Xash3D
```
# Make sure that python can eat whatever non-western locale you might have
export PYTHONIOENCODING=utf-8

cd xash3d-fwgs
./waf configure -8 -T debug -o build/amd64-debug --prefix=build/amd64-debug-prefix --sdl2=C:\\SDK\\SDL2-2.0.14
./waf build && ./waf install
cd ..
```
Now xash3d engine is installed in `xash3d-fwgs/build/amd64-debug-prefix`.

### Copy Half-Life data
Just copy the entire `Half-Life/valve` directory to `xash3d-fwgs/build/amd64-debug-prefix/valve`.

### Copy SDL dll
Copy `C:\SDK\SDL2-2.0.14\lib\x64\SDL2.dll` to `xash3d-fwgs/build/amd64-debug-prefix/`

### Build HLSDK-Xash3d
This is required because native/original Half-Life client.dll is 32-bit, and we're not.
```
cd hlsdk-xash3d
./waf configure -8 -T release -o build/amd64-release --prefix=build/amd64-release-prefix
./waf build
cd ..
```
Note that there's no `./waf install`. It's broken.
Manually copy resulting
- `hlsdk-xash3d/build/amd64-release/cl_dll/client_amd64.dll` to `xash3d-fwgs/build/amd64-debug-prefix/valve/cl_dlls/client_amd64.dll`
- `hlsdk-xash3d/build/amd64-release/dlls/hl_amd64.dll` to `xash3d-fwgs/build/amd64-debug-prefix/valve/dlls/hl_amd64.dll`

## Run
Now you can cd to `xash3d-fwgs/build/amd64-debug-prefix` and run `xash3d.exe`
Example command line: `xash3d -ref vk -vkdebug -dev 2 -log +map c1a0d` where:
- `-ref vk` engages Vulkan renderer
- `-vkdebug` ensures that additional debug checks/labels are present (useful for renderdoc-debugging) and that validation layers are engaged (useful to lower probability of corrupting gpu state)
- `-dev 2` enables verbose logging and console access
- `-log` makes all console log messages written into `engine.log` file, useful for debugging too
- `+map c1a0d` makes you load a semi-useful map immediately, spares you from navigating menus, etc.

You can also pass `-rtx` argument which will try to force-enable RTX extensions. As of 2021-02-22 it doesn't do anything else yet.