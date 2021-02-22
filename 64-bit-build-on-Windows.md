Oh boy


1. Get SDL2
2. Unpack it somewhere (e.g. `C:\SDK\SDL2-2.0.14`)
3. 

`git clone https://github.com/w23/xash3d-fwgs`
`git submodule update --init --recursive`

`export PYTHONIOENCODING=utf-8`
`./waf configure -8 -T debug -o build/amd64-debug --prefix=build/amd64-debug-prefix --sdl2=C:\\SDK\\SDL2-2.0.14`
`./waf build && ./waf install`

copy Half-Life/valve to build/amd64-debug-prefix/valve

build hlsdk-xash3d
copy dll cl_dlls ...