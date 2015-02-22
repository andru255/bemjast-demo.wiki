# Welcome to the bemjast-demo wiki!

In this project its used a custom gulp task called "bemjast" which generates blocks, modules and views with the idea of agilize the development in create a view under BEM method.

## Note
The use of modules and views comes from [flux project](https://github.com/frontend-labs/flux)

## Requirements
Its necesary install nodejs

## Install
Run:

`npm install`

## After installed the npms
Run this commands in terminal for see the demo in the browser:

`gulp; gulp serve`

## Options
Exists this options by default currently:

    var defaults = {
        blockJadePath: "./dummy/jade/_blocks/",
        blockStylusPath: "./dummy/stylus/_blocks/",
        moduleJadePath: "./dummy/jade/modules/",
        moduleStylusPath: "./dummy/stylus/modules/",
        pathAllModulesStylus: "./dummy/stylus/modules/all/",
        fileNameAllModulesStylus: "all"
    };


## How to configure
You can see the task in the gulpfile.js in the root directory:

    runMainTask("bemjast", {
        params: process.argv,
        blockJadePath: SRC_PATH + "jade/_blocks/",
        blockStylusPath: SRC_PATH + "stylus/_blocks/",
        moduleJadePath: SRC_PATH + "jade/modules/",
        moduleStylusPath: SRC_PATH + "stylus/modules/",
        pathAllModulesStylus: SRC_PATH + "stylus/modules/all/",
    });


Here the list of bemjast command

* Generate a global block

`gulp bemjast -b block_name`

* Generate a module

`gulp bemjast -m module_name` 

* Generate a view in module

`gulp bemjast -m module_name -v view_name`

* Generate a block for an especific module

`gulp bemjast -m module_name -b block_name`

* Generate a block for an especific view

`gulp bemjast -m module_name -v view_name -b block_name`