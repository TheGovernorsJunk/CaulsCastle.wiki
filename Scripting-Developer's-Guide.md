## Tutorial
### Introduction
This tutorial aims to get a scripter comfortable with Tantech's Lua API. It assumes a familiarity with Lua 5.3. If you're not already familiar with the language, please go through [the official documentation](http://www.lua.org/manual/5.3/) and pay special attention to the chapters "Basic Concepts," "The Language," and "Standard Libraries." You will not need to concern yourself with interfacing with C since that task has already been done by the engine.

A scripter does not need to compile the engine in order to do work. The engine dynamically loads scripts and executes them on the fly. Therefore, a scripter may simply use the binary executables of MetroidClone downloadable at [AppVeyor](https://ci.appveyor.com/project/evinstk/metroidclone/build/artifacts). This tutorial makes use of the MapRunner project, which you can either compile yourself from the repository or get from the zip archive at the download link.

### MapRunner
MapRunner is a simple project designed to load a script chosen by the user at runtime. It's best started either from Visual Studio or from the command line (cmd.exe or Git bash) since it requires an argument to run. (You can also create a Windows shortcut with a target to the executable and the argument, but this can be somewhat awkward.)

#### Setup
##### Visual Studio
If you are compiling from Visual Studio, you can supply the argument in the project settings. Right-click on the MapRunner project in the Solution Explorer and select Properties. Select the Debugging menu and ensure you have these settings:
> Command Arguments: samples\map01\map.lua  
> Working Directory: $(ProjectDir)..\\..

The argument is a path to a Lua export from Tiled. The working directory setting sets the root of the project as the working directory when you run MapRunner. This allows the `samples` and `assets` directories to be visible to the project without awkward relative paths.

Ensure the project runs by building the solution, setting MapRunner as the StartUp project (right-click MapRunner in the Solution Explorer and click Set as StartUp Project), and running. You should see the map appear in a new window and prompt in a console input.

##### Command Line
If you're running from the command line, you've most likely downloaded the binaries from AppVeyor. Otherwise, you should use the Visual Studio method above.

Run either cmd.exe (search it in Windows) or Git bash and enter the following commands. (Note: If using Git bash, substitute backslashes ("\\") for forward slashes ("/").)

    $ cd path\to\metroid_clone
    $ .\MapRunner.exe samples\map01\map.lua

This will run MapRunner loading the script at the given path. You should see a new window of the loaded map and a console input prompt.

#### MapRunner Execution
MapRunner is designed to be very simple. It initializes Tantech's component modules and entity system, loads a map and script, provides console input for runtime scripting, and that's it.

Take a look at the samples/map01 directory. There are three files of interest.
 * **map.tmx.** This is the TMX file loaded by the Tiled program. You can edit the map's contents with Tiled by loading this file. The engine currently does *not* load the TMX file; in fact, it has no knowledge of it whatsoever.
 * **map.lua.** This is a Lua file exported from Tiled. After making changes to the map, the map designer can export the map in Tiled into a Lua format. This is the file loaded by the Tantech engine; it is the argument supplied to the MapRunner executable.
 * **main.lua.** This is an optional custom Lua file written by a scripter. After MapRunner loads the given map, it searches for a `main.lua` file in the same directory as the map. If none is found, it logs a warning to the console but continues to load the map. `main.lua` contains a `main` function. Much like most C-style languages, the `main` function is the entry point for the script's execution. If the `main.lua` file does not contain a `main` function, the engine throws an exception and MapRunner quits in an error state.

The scripter's work is done in `main.lua`. The scripter is free to make as many Lua files as they want and import them as necessary, but the engine requires there to be a `main` function in `main.lua` to run.

### The Entity-Component System and Lua
Tantech engine is built as an entity-component system (ECS) style of game engine. The concept can be a bit jarring to those used to more class-based entity systems, but its benefits&mdash;especially in scripting environments&mdash;outweigh its initial counterintuitiveness. This section introduces the concept of an entity-component system.

Generally, **"entity"** in a game engine is a term used to denote an object in the game world. These are sometimes called GameObjects in other game engines. The player's avatar, for example, is an entity (as are the enemies they encounter, items they collect&mdash;basically anything that can be individualized in the game world).

In the context of an ECS, an entity is a _handle_ for a collection of components. This is an important concept to grasp. At an entity's creation, it has no properties associated with it whatsoever. It has no position in the world, sprite to render, etc. It's simply a handle used to associate multiple components with each other.

In order for an entity to have any kind of meaning in the game world, it must be assigned components. A **component** represents some property of an entity. If you want to give your entity a position in the game world, you would assign it a transform component, which stores a matrix that transforms an entity's local coordinates into world coordinates (more on this later).

We also need to be able to destroy entities when they are no longer required. If your avatar destroys an enemy, then the engine should free up the resources used by its entity. Tantech engine is designed so that once an entity is marked as destroyed, then all of its associated components are freed as well.

That is the gist of an entity-component system. Now we'll cover how Tantech engine exposes its ECS interface to the Lua scripter.

### Tantech Lua API
Communication with the running Tantech engine is facilitated through a global object `te` in Lua. The following methods are available on the engine object:

    -- Entity handling
    te:printEntities
    te:getEntity

    -- Component modification
    te:translatef
    te:translateWorldf
    te:translatev
    te:translateWorldv
    te:scalef
    te:scalev

## Concepts
### Lua
The scripting language of choice is [Lua](http://www.lua.org). As it says in the language's "About" page, "Lua is a powerful, fast, lightweight, embeddable scripting language." It's ability to be embedded in C programs makes it a good choice for this project.

Tantech engine exposes an API to Lua allowing scripts to configure how the engine is run. A scripter can create an entity, assign it components (e.g., transform component, animation component, physics component, etc.), and let the engine handle the rest.

### Scripting vs. Programming
In general, the distinction between the terms "scripting" and "programming" is mostly artificial. In this context, we will employ a specialized usage. "Programming" refers to writing the low-level instructions that the CPU and GPU perform to process input, update world state, and render a frame to the screen. Programmers work on the engine side of the code. "Scripting" refers to using the API exposed by the engine in a high-level manner to create things like characters, events, items&mdash;things your gamer is interested in.

By this usage, nothing necessitates that programming or scripting be done in a particular language. By convention here, programmers write in C++ whereas scripters write in Lua, but scripters in principle could also write in C++ in a more high-level manner if they were so inclined (this is the setup for games like FTL: Faster Than Light). We've chosen to delineate the two activities along language boundaries in order to skip the compilation step required by C++. That way anyone can tweak the script without having to recompile.