This should be a list of more or less valuable tips for server owners. 

1. Enable `techage_use_marshal` and `techage_use_sqlite` due to performance reasons
2. Don't use the mod `areas`. The mod `protector` is much more efficient, especially with many protected areas.
3. Mods like `drops` do not fit to techage. The TA1 hammer but also the rinser will likely not work as expected.
4. The mod `hyperloop` replaces other teleportation mods like `travelnet`. Installing `travelnet` at the same time only makes sense if players do not have access to the mod. In addition, the mod `hyperloop` has recipes adapted to techage to increase the aluminum requirement. Without `hyperloop` this aluminum sink is missing.
4. Set `max_forceloaded_blocks` in `minetest.conf` to a value according to `techage_max_num_forceload_blocks` and the maximum number of players for the server.
5. Set `techage_modified_recipes_enabled = true` to enable enabled alternative recipes for steel and bronze
6. Set `techage_oil_exploration_seed` to any value and keep this value confidential. Otherwise, the position of oil fields can be explored on a local server.
