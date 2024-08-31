## Embedded modules

For configuration options see [dynisland-modules](https://github.com/cr3eperall/dynisland-modules)

## Third party modules

Documentation and templates on how to create custom modules will come in the future

Modules are rust dynamic libraries that export a specific function and use `dynisland-core` to communicate with the app,  
These can be put in `.config/dynisland/modules` and they will be loaded when dynisland starts.

For now there are no third party modules.