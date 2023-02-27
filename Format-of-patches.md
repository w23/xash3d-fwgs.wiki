#### Where to get the information from
* Get surface id via `ui_infotool 1`, or via [bspguy](https://github.com/wootguy/bspguy) (debug info panel face id item).
* You can get entity id through ~~`ui_infotool 1`~~ `engine.log` (`-dev 2 -log`), or through [bspguy](https://github.com/wootguy/bspguy) (debug info panel entity id item).

Patches are located in `modname/luchiki/maps/mapname.bsp.patch` where modname is the name of the mod (valve for hl), mapname is the name of the target map. Examples are in `ref/vk/data/valve/luchiki`.

The format is similar to [PBR-material-format](https://github.com/w23/xash3d-fwgs/wiki/English:-PBR-material-format), only the keys are different.

You can reload on-the-fly patches via the `vk_rtx_reload_patches` command (will not update removable surfaces at this time). You can key in, for example `bind m vk_rtx_reload_materials`.

#### Features list

##### Change texture on the edge
```
{
"_xvk_surface_id" "id" // target edge, can be a set of ids with a space
"_xvk_texture" "texturename"
}
```

##### Remove edge 
```
{
"_xvk_surface_id" "id" // target edge, can be a set of ids with a space
}
// Alternatively, you can specify an empty texture via "_xvk_texture" ""
```

##### Add or change the emissive of texture
```
{
"_xvk_surface_id" "id" // target edge, can be a set of ids with a space
"_light" "R G B V"
}
```


##### Add entity
```
{
"classname" "light" // instead of light it can be any of halflife.fgd, but right now only light sources are supported
"key" "value" // the desired keys to be assigned to the entity
}
```

##### Change entity
```
{
"_xvk_ent_id" "id" // target entity, some light source, could be multiple ids with a space
"_light" "R G B V" // overwrite the light parameters with your own
"origin" "X Y Z" // change the entity's position
}
```

##### Remove entity
```
{
"_xvk_ent_id" "id" // target entity, there can be multiple id's with a space
}
```

##### Change the radius of the light source to pass through the interfering edges
```
{
"_xvk_ent_id" "id" // the target entity of the light, there can be multiple id's with a space
"_xvk_radius" "100" // radius value, the "radius" key will be ignored (see #259)
}
```


