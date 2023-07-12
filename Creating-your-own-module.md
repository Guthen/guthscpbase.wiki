## Setting up the file structure
Consider the following as the module file structure:
```lua
lua/
└── guthscp/
    └── modules/
         └── <module_id>/
             ├── <*/>      --  optional folders containing lua files
             ├── <*.lua>   --  optional lua files
             └── main.lua  --  the entry point
```

You have to create a folder in `lua/guthscp/modules/` and its `main.lua` file where all the module informations *─ such as the author name, version, file requires, dependencies, the configuration, etc..* must be defined. 

The **name of your module folder** is **very important** since it will be used by the module system as **your module identifier** in the code, thus name it carefully. I personally advise writing in lower-case (so it do not cause issues on Linux servers) without spaces (so it's easier to access in the code later), for instance: `guthscpkeycard`, `guthscp096` and so on..

You can then optionally create as many `.lua` files and folders as you want and freely organise them. As everything is parented to your unique module folder, you don't have to worry about conflicting file names.

## Defining the module
Open your `main.lua` and start by creating a `MODULE` local table which you return at the end of the file as follow:
```lua
local MODULE = {}

return MODULE
```
The `MODULE` table is what defines your module, it will contains various informations like, as stated before, your author name, the module version, files & folders to includes, the dependencies, etc.. 

Now, you have to fill your `MODULE` table with the required properties:
```lua
local MODULE = {
    name = "My Module",
    author = "Me",
    version = "1.0.0-dev",
    description = "My module is awesome! :)",
    icon = "icon16/new.png",
}
```
This is the bare minimum to make a module register through the module system and to see it in the `guthscpbase` menu. 
Of course, edit them as you'll like.

Your module is now registered in the `guthscp.modules` table. You may want access to it (for instance in your other scripts files) by using `guthscp.modules.<my_module_id>`. 

### Enabling Hot-Reload
As you are developping your own module, you may want to do changes to your files without having to reload the server/game.

This is really simple, you just have to call the function `guthscp.module.hot_reload` before the `return MODULE` of your `main.lua`:
```lua
local MODULE = {
    --  my properties
    --  ...
}

guthscp.module.hot_reload( "<my_module_id>" )
return MODULE
```

Now, each time you want to reload your module properties, dependencies, configuration or requires in-game, you just have to save your `main.lua` (gmod's hot reload will run the file and so this function will reload the entire module).

### Module Properties
You may want to see the full list of available properties, so here it is.

#### `<string>` **`name`**
Name of the module, used in the menu

#### `<string>` **`author`**
Author of the module, used in the menu

#### `<string>` **`version`**
[Semantic Version](https://semver.org) of the module, used for dependency and online version checking. **Pre-Release** labels are supported but **Build Metadata** are not.

#### **`(optional)`** `<string>` **`description="No description"`**
Description of the module, used in the menu. Multilines string are supported.

#### **`(optional)`** `<string>` **`icon="icon16/brick.png"`**
Icon path of the module, used in the menu. The pointed material must be a 16x16px image, use a [Silkicon](http://www.famfamfam.com/lab/icons/silk/preview.php) or make your own.

#### **`(optional)`** `<table>` **`dependencies={}`**
A `<string>`/`<string>` dictionary declaring the required modules and their versions to check by the module system before initializing this module. The key must be the module's identifier and the value must be the minimum compatible version. 

If a **dependency** is not found, **this module WILL instantly fail to initialize** and an error message will be visible in the console.

If a **dependency** have a **lower local version than the required version** defined in this dictionary, **this module WILL instantly fail to initialize** and an error message will be visible in the console. 
Using a dependency pre-release version (=having a `-<tag>` at the end of the version, for instance: `1.0.0-dev`) with the same major, minor and patch versions as the required WILL bypass this rule and will log a warning message instead.

You should always have the `base` module as a dependency, in order to ensure that a compatible version of `guthscpbase` with your module will be used on the server.

For example:
```lua
dependencies = {
    base = "2.0.0",
    --  add more dependencies here..
},
```

#### **`(optional)`** `<table>` **`requires={}`**
A `<string>`/`<@guthscp.REALMS>` dictionary declaring the files and folders relative to your module's folder to load during the initialization phase. The key must be the relative path and the value must be the including realm (either `guthscp.REALMS.SERVER`, `guthscp.REALMS.CLIENT` or `guthscp.REALMS.SHARED`).

Requiring a folder WILL NOT require all its sub-folders recursively, you have to list all sub-folders manually or to do it yourself in the `MODULE:init` (you can use `@guthscp.require_folder`).

For example, considering this module's file structure:
```lua
my_module/
├── client/         --  client files
│   ├── subdir/
│   │   └── ignore.lua
│   ├── file1.lua
│   └── file2.lua
│   server/
│   ├── myfile.lua  --  server file
│   └── ignore.lua  --  I don't want this file to be loaded
├── myfile.lua      --  shared file
└── main.lua        --  the entry point
```
The following `requires`..:
```lua
requires = {
    ["client/"] = guthscp.REALMS.CLIENT,            --  load all folder's files (not recursive!)
    ["server/myfile.lua"] = guthscp.REALMS.SERVER,  --  only load `server/myfile.lua`
    ["myfile.lua"] = guthscp.REALMS.SHARED,         --  works also on root's folder
},
```
..will load the following files to their respecting realm-side:
```lua
my_module/
├── client/         --  clientside
│   ├── file1.lua
│   └── file2.lua
│   server/         --  serverside
│   └── myfile.lua
└── myfile.lua      --  shared
```

#### **`(optional)`** `<string>` **`version_url=nil`**
URL to a (preferably) raw body page where the online version will be retrieved. If your module is available on a public Github repository, you can put the raw URL of the `main.lua` file.

#### **`(internal)`** `<string>` **`id`**
Identifier of the module, used for registering in the configuration and the module systems. **This variable SHOULD NOT be edited manually, this is automatically set to your module folder's name!**

#### **`(internal)`** `<table>` **`_`**
Internal table used by the module system to store states. You should not edit them.

##### `<bool>` **`is_initialized=false`**
Is the module fully initialized? Set to `true` after `MODULE:init` method has been called by the module system.

##### `<@guthscp.VERSION_STATES>` **`version_check=guthscp.VERSION_STATES.NONE`**
Current state of the local version, set by the online version checking. If `MODULE.version_url` is equal to `nil`, the variable will never change and the following will not occur. 

Set to `guthscp.VERSION_STATES.PENDING` during module initialization. During the hook `GM:InitPostEntity`, a timer will be created to retrieve online versions of all the modules which have `MODULE.version_url` set. When the remote version is retrieved, `MODULE.version_check` will be set to either `guthscp.VERSION_STATES.UPDATE` or `guthscp.VERSION_STATES.OUTDATE` depending on the comparison result between the local and the online versions. 

##### `<string>` **`online_version="0.0.0"`**
Version retrieved by the online version checking. Set at the same time as `MODULE.version_check`'s final result.

##### `<table>` **`warnings={}`**
List of registered warnings, useful to alert users of something in the module's page menu. Used by methods `MODULE:add_warning` and `MODULE:add_error`, which you can use. The module system use it to alert from **updates** (using online version checking), different **dependency's major version** and usage of **development versions**.

## Customizing the Menu
By setting the `MODULE.menu`, you will be able to customize your module's menu.

The setup should look like this:
```lua
local MODULE = {
    --  some properties...
}

MODULE.menu = {
    --  here we will customize our menu:
    --  config = {},
    --  pages = {},
    --  details = {},
}

--  some code...

return MODULE
```

### Adding configuration
*TODO*


### Adding pages
Pages are additionals [DForms](https://wiki.facepunch.com/gmod/DForm) that will be created in the module's menu. 

To do so, you need to specify the `pages` table variable. 

Each 'page' element must be a `function<DForm>` which will modify its own form as you want it to be.

#### Example
**Work-Arounds** page, code from [base](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/modules/base/main.lua) module:
```lua
MODULE.menu = {
	pages = {
		--  workaround
		function( form )
			form:SetName( "Work-Arounds" )

			form:Help( "This is where you can toggle fixes of other addons" )

			--  populate workarounds
			local checkboxes = {}
			for k, v in pairs( guthscp.workarounds ) do
				local checkbox = form:CheckBox( v.name )
				checkbox:SetChecked( v:is_enabled() )
				checkbox:SetDisabled( not v:is_active() )
				checkboxes[k] = checkbox
			end

			--  apply changes
			local button = form:Button( "Apply" )
			function button:DoClick()
				--  some non-related code...
			end
		end,
	},
}
```

### Adding details
By default, some module properties will show in the sidebar, such as:
+ the **author** name
+ the local **version**
+ the remote **version** (if `MODULE.version_url` was set and the request was successful)

If you want to customize your module's sidebar such as adding informations & links, you have to specify the `details` table variable and add all the content you want. 

Each **string** element will show as a category in the sidebar.
You can also give a structured **table** to create links, actions or texts:
#### Structure
##### `<string>` **`text`**
Text of the label

##### **`(optional)`** `<string>` **`icon=nil`**
Icon path of the detail, used in the menu. The pointed material must be a 16x16px image, use a [Silkicon](http://www.famfamfam.com/lab/icons/silk/preview.php) or make your own. You can also use the [icons](https://github.com/Guthen/guthscpbase/tree/remaster-as-modules-based/materials/guthscp/icons) released with the base. 

##### **`(optional)`** `<string>` **`url=nil`**
URL to open when the user clicks on this detail. NOT compatible with the `callback` property.

##### **`(optional)`** `<function>` **`callback=nil`**
Custom callback to run when the user clicks on this detail. NOT compatible with the `url` property.

#### Example
Code from [base](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/modules/base/main.lua) module:
```lua
MODULE.menu = {
	details = {
		"Wiki",
		{
			text = "Read Me",
			icon = "icon16/information.png",
			url = "https://github.com/Guthen/guthscpbase/blob/master/README.md",
		},
		{
			text = "API",
			icon = "icon16/script_code.png",
			url = "https://github.com/Guthen/guthscpbase/wiki/API",
		},
		--  ...
		"Social",
		{
			text = "Github",
			icon = "guthscp/icons/github.png",
			url = "https://github.com/Guthen/guthscpbase",
		},
		{
			text = "Steam",
			icon = "guthscp/icons/steam.png",
			url = "https://steamcommunity.com/sharedfiles/filedetails/?id=2139692777",
		},
		--  ...
	},
}
```