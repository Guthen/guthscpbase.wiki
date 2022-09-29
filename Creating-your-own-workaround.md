## What is a workaround?
A workaround is a system which can be toggled on & off (in the `Base`'s page menu). Its purpose is mainly to allow users to choose to fix issues & conflicts with external addons. A workaround can be targeted for a specific realm (server, client or both) in order to fix all eventual issues.

All workarounds (except during hot reload) are initialized during the `GM:InitPostEntity` hook, assuming that during this time, all fixable hooks should be defined. 

### Examples
See these two examples from the base:
+ [`cptbase_shouldcollide.lua`](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/modules/base/workarounds/cptbase_shouldcollide.lua)
+ [`playable_piano_playeruse.lua`](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/modules/base/workarounds/playable_piano_playeruse.lua)

## Setting up the file structure
There are multiple ways of setting up the file structure to define the workarounds:
+ creating the Lua file in `lua/autorun/`
+ creating the Lua file in `lua/guthscp/base/workarounds/`
+ **creating the Lua file in a folder of your module and add it to your [`requires`](https://github.com/Guthen/guthscpbase/wiki/Creating-your-own-module#optional-table-requires)** *(recommended)*

*Note: the workaround must be defined as shared (both for server & client)*

## Defining the workaround
Open your script and start by creating a `WORKAROUND` local table which you register as follow:
```lua
local WORKAROUND = {}

guthscp.workaround.register( "my_workaround_id", WORKAROUND )
```
The `WORKAROUND` table is what defines your workaround, it will contains properties like the name, the targeted realm & methods that you will define. You also have to **specify the identifier of your workaround** yourself in the registering function call: **choose a unique & recognizable name** so it doesn't conflict with any other workarounds.

Now, you should fill the required properties:
```lua
local WORKAROUND = {
    name = "My Server-Side Workaround",
    realm = guthscp.REALMS.SERVER,
}
```
This is the bare minimum to make a workaround register in the system and to see it in the `guthscpbase` menu.
Of course, edit them as you'll like.

### Workaround Properties
You may want to see the full list of available properties, so here it is.

#### `<string>` **`name`**
Name of the workaround, used in the menu

#### `<@guthscp.REALMS>` **`realm`**
Realm of the workaround, this define in which realm (server, client or both) the workaround should behave (allowing to call `@WORKAROUND:on_enabled` & `@WORKAROUND:on_disabled` accordingly). For example, if you want to fix a server-side hook, you should define the workaround on the server realm.

#### **`(internal)`** `<string>` **`id`**
Identifier of the workaround, used for registering in the system. **This variable SHOULD NOT be edited manually, this is automatically set to the identifier you stated in the registering function call!**

#### **`(internal)`** `<bool>` **`_is_enabled=false`**
Is the workaround currently enabled? Set by `@WORKAROUND:set_enabled`.

#### **`(internal)`** `<bool>` **`_is_active=false`**
Is the workaround able to be enabled? Set to the result of `@WORKAROUND:init` method when called by the workaround system.

### Workaround Methods
#### [**`(overridable)`** `<bool>` **`WORKAROUND:init()`**](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/workaround/meta.lua#L15-L23)
Method to override, called when the workaround is getting initialized, either during the `GM:InitPostEntity` hook or during the registering if the hook already passed (for hot reload).

You have to return a boolean value, specifying if the workaround can be enabled later on: useful to indicate that your workaround can't function due to a lack of a certain hook/dependency.

#### [**`(overridable)`** `<void>` **`WORKAROUND:on_enabled()`**](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/workaround/meta.lua#L111-L112)
Method to override, called when the workaround is enabled on the targeted realm.

#### [**`(overridable)`** `<void>` **`WORKAROUND:on_disabled()`**](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/workaround/meta.lua#L114-L115)
Method to override, called when the workaround is disabled on the targeted realm.


#### [`<bool>` **`WORKAROUND:get_hook( name, id )`**](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/workaround/meta.lua#L25-L49)
#### [`<bool>` **`WORKAROUND:is_enabled()`**](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/workaround/meta.lua#L51-L53)
#### [`<bool>` **`WORKAROUND:is_active()`**](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/workaround/meta.lua#L55-L57)
#### [`<void>` **`WORKAROUND:set_enabled( is_enabled )`**](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/workaround/meta.lua#L59-L88)
#### [`<void>` **`WORKAROUND:sync()`**](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/workaround/meta.lua#L90-L109)
