## Creating the file structure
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

You have to create a folder in `lua/guthscp/modules/` and its `main.lua` which is the file where all the module informations *─ such as the author name, version, file requires, dependencies, the configuration, etc.* must be defined. The **name of your module folder** will be used by the module system as **your module identifier** in the code, thus name it carefully. I personally advise writing in lower-case (so it do not cause issues on Linux servers) without spaces (so it's easier to access in the code later), for instance: `guthscpkeycard`, `guthscp096` and so on..

You can then optionally create as many `.lua` files and folders as you want and freely organise them. As everything is parented to your unique module folder, you don't have to worry about conflicting file names.

## Defining the module
TODO!