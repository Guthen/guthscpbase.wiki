## Why is the documentation in the source code?
The documentation of all the functions in `guthscpbase` are made and will remain in the source code for two reasons:

1. As there is no documentation generator for the *code documentation convention* I use, it is less work to only maintain one side.
2. It allows you *─ as a (probably) future module developper,* to fully understand the limitations and usage of the code behind these functions since you can directly read the source code at the same time that reading its documentation.

*summary: usual developper laziness*

## Source Code
+ [`guthscp/`](https://github.com/Guthen/guthscpbase/tree/remaster-as-modules-based/lua/guthscp)
	+ [`keter/`](https://github.com/Guthen/guthscpbase/tree/remaster-as-modules-based/lua/guthscp/keter)
		+ [`config/`](https://github.com/Guthen/guthscpbase/tree/remaster-as-modules-based/lua/guthscp/keter/config)
			+ [`cl_init.lua`](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/config/cl_init.lua): client-side part of the configuration system, mostly vgui related code
			+ [`helpers.lua`](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/config/helpers.lua): configuration helpers functions to create custom elements
			+ [`shared.lua`](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/config/shared.lua): shared part of the configuration system
			+ [`sv_init.lua`](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/config/sv_init.lua): server-side part of the configuration system
		+ [`core/`](https://github.com/Guthen/guthscpbase/tree/remaster-as-modules-based/lua/guthscp/keter/core)
			+ [`client/`](https://github.com/Guthen/guthscpbase/tree/remaster-as-modules-based/lua/guthscp/keter/core/client)
				+ [`cl_sound_channel.lua`](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/core/client/cl_sound_channel.lua): client-side part of the custom sound system
				+ [`cl_spawnmenu.lua`](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/core/client/cl_spawnmenu.lua): custom spawnmenu
			+ [`server/`](https://github.com/Guthen/guthscpbase/tree/remaster-as-modules-based/lua/guthscp/keter/core/server)
				+ [`sv_entity_breaking.lua`](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/core/server/sv_entity_breaking.lua): custom entity breaking system
				+ [`sv_sound_channel.lua`](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/core/server/sv_sound_channel.lua): server-side part of the custom sound system 

			+ [`shared/`](https://github.com/Guthen/guthscpbase/tree/remaster-as-modules-based/lua/guthscp/keter/core/shared)
				+ [`data.lua`](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/core/shared/data.lua): utility functions for filesystem management 
				+ [`sound.lua`](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/core/shared/sound.lua): function to play a client sound
				+ [`npcs.lua`](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/core/shared/npcs.lua): managing a list of active NPCs
				+ [`team.lua`](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/core/shared/team.lua): utility functions for getting active SCPs players & managing the `TEAM_` names
		+ [`module/`](https://github.com/Guthen/guthscpbase/tree/remaster-as-modules-based/lua/guthscp/keter/module)
			+ [`loader.lua`](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/module/loader.lua): module loader system, handle everything
			+ [`meta.lua`](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/module/meta.lua): define the `MODULE` class: its properties and its methods
		+ [`helpers.lua`](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/helpers.lua): utility functions for semantic versioning
		+ [`table.lua`](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/table.lua): utility functions for table manipulation