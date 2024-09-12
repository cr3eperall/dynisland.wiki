## Embedded modules

For configuration options see [dynisland-modules](https://github.com/cr3eperall/dynisland-modules)

## Third party modules

Documentation: [dynisland-core Wiki](https://github.com/cr3eperall/dynisland-core/wiki)

Template: [dynisland-module-template](https://github.com/cr3eperall/dynisland-module-template)

Modules are rust dynamic libraries that export a specific function and use `dynisland-core` to communicate with the app,  
These can be put in `.config/dynisland/modules` and they will be loaded when dynisland starts.