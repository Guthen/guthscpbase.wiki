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
#### [**`(overridable)`** `<bool>` **`WORKAROUND:init()`**](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/workaround/meta.lua#L17-L25)
Method to override, called when the workaround is getting initialized, either during the `GM:InitPostEntity` hook or immediatly for hot reload.

You have to return a boolean value, specifying if the workaround is active: useful to indicate that your workaround can't function due to a lack of a certain hook/dependency.

#### [**`(overridable)`** `<void>` **`WORKAROUND:on_enabled()`**](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/workaround/meta.lua#L190-L191)
Method to override, called when the workaround is enabled on the targeted realm.

#### [**`(overridable)`** `<void>` **`WORKAROUND:on_disabled()`**](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/workaround/meta.lua#L193-L194)
Method to override, called when the workaround is disabled on the targeted realm.


#### [`<bool>` **`WORKAROUND:register_hook( slot, name, id )`**](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/workaround/meta.lua#L27-L59)
Register the current callback of the specified hook at given slot. Returns whether the hook has been found

#### [`<bool>` **`WORKAROUND:find_hook( slot, name, condition )`**](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/workaround/meta.lua#L61-L82)
Find a hook matching the callback condition and register it at given slot. Useful for finding hooks with randomized identifiers. Returns whether the hook has been found

#### [`<bool>` **`WORKAROUND:override_hook( slot, callback )`**](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/workaround/meta.lua#L84-L98)
Override the game hook's callback at given slot. Doesn't modify the internal registery

#### [`<bool>` **`WORKAROUND:remove_hook( slot )`**](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/workaround/meta.lua#L100-L113)
Delete the game hook's callback at given slot. Doesn't modify the internal registery

#### [`<bool>` **`WORKAROUND:restore_hook( slot )`**](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/workaround/meta.lua#L115-L128)
Restore the game hook's callback at given slot to registered callback. Doesn't modify the internal registery

#### [`<bool>` **`WORKAROUND:is_enabled()`**](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/workaround/meta.lua#L130-L132)
#### [`<bool>` **`WORKAROUND:is_active()`**](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/workaround/meta.lua#L134-L136)

#### [`<void>` **`WORKAROUND:set_enabled( is_enabled )`**](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/workaround/meta.lua#L138-L167)
Change enabled state if the workaround is active. 

***NOTE: read source code docs***

#### [`<void>` **`WORKAROUND:sync( ply )`**](https://github.com/Guthen/guthscpbase/blob/remaster-as-modules-based/lua/guthscp/keter/workaround/meta.lua#L169-L188)
Synchronizes the workaround either to server (if called on client), to given player (if `ply` is set) or to everyone.
