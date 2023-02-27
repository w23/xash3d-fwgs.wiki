To make a raytraced renderer work in mod you will need:
1. Build your mod's dll in 64bit. For example [hlsdk-xash3d](https://github.com/FWGS/hlsdk-xash3d) is now easily configured in 64bit with a `-8` command, like:
```cmd
set DEST=D:\games\xash3d-fwgs\valve\
waf configure -8 -T debug
waf build
copy /Y .\build\cl_dll\client_amd64.dll %DEST%\cl_dlls\
copy /Y .\build\cl_dll\client_amd64.pdb %DEST%\cl_dlls\
copy /Y .\build\dlls\hl_amd64.dll %DEST%\dlls\
copy /Y .\build\dlls\hl_amd64.pdb %DEST%\dlls\
```
2. Add rad files to maps, for this you should put them in `\modname\maps\`, the global rad file should be called `light.rad`, it is loaded by default for all maps, then `mapname.rad` overwrites values from it. If rad files are lost, you can take the base light.rad from `ref/vk/data/valve/maps` as a basis. You can reload on-the-fly light via the `vk_rtx_reload_rad` command (you can key in, for example `bind k vk_rtx_reload_rad`).
3. If necessary [use the map patches](https://github.com/w23/xash3d-fwgs/wiki/English:-Format-of-patches). For example you can redefine light for specific surfaces, remove light sources used to bypass qrad/hlrad limitations. All this without recompiling the maps! Examples are in `ref/vk/data/valve/luchiki`.
4. [Add materials](https://github.com/w23/xash3d-fwgs/wiki/English:-PBR-material-format). You can look at the basic materials in `valve\pbr` ([download](https://rtxash.omgwtf.ru/Half-Life-RTX/Half-Life-PBR/src/branch/master)).