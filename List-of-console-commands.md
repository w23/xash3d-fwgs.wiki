* General
  * `vk_rtx_toggle` or  `vk_rtx 0|1` - Switch renderer to normal mode or to rtx mode. Assign the toggle to a key like this `bind t vk_rtx_toggle`.
  * `vk_rtx_bounces` - Number of light bounces. 
  * `vk_device_target_id` - Set video cards ID with ray extension support (if you have many video cards).
  * `r_show_devices` - Print all available GPUs in the system.

* For debugging/development
  * `ui_infotool` - Enable surface information mode.
  * `vk_rtx_reload` - Reload the shaders.
  * `vk_rtx_reload_material` - Reload materials.
  * `vk_rtx_reload_rad` - Reload rad files.
  * `vk_rtx_reload_patches` - Reload patch files (does not update surface deletion).
  * `vk_lights_dump` - Output the list of light sources to the console/log (`-dev 2` ?).
  * `vk_rtx_light_begin` - The sequence number from which to start bouncing light sources.
  * `vk_rtx_light_end` - Order number from which to end light source cutoff.
  * `vk_rtx_freeze` - Freeze the renderer, while you can move around the map. Obsolete, better to use `playersonly`.
  * `r_lightmap` - Enable lighting only mode, almost like in gl, but showing normals and reflections.