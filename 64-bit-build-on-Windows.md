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
```

### HLSDK-Xash3D

## Build Xash3D
```
# Make sure that python can eat whatever non-western locale you might have
export PYTHONIOENCODING=utf-8

./waf configure -8 -T debug -o build/amd64-debug --prefix=build/amd64-debug-prefix --sdl2=C:\\SDK\\SDL2-2.0.14
./waf build && ./waf install
```

copy Half-Life/valve to build/amd64-debug-prefix/valve

build hlsdk-xash3d
copy dll cl_dlls ...