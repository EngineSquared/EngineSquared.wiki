# Installation

## Requirements

- [Xmake](https://xmake.io/#/)

Xmake will install most of the dependencies automatically.

### When running on Linux / Unix systems

It may be necessary to install graphical packages for the rendering plugins to work properly.
When running a build using xmake, compilation errors will tell what specific system-wide packages are missing.

## Compile the library

1. Run `xmake build`
2. Install required dependencies if needed (or use `xmake build -y` to install them automatically)

## Compile against Engine²

Right now, the only way to compile against Engine² is to compile against a local copy of the repository.
This is done by adding the following lines to your `xmake.lua` file:

```lua

-- at the root of the xmake:
includes("../EngineSquared/xmake.lua") -- or any other path to the Engine² repository

target("YourTarget")
    ...
    add_deps("EngineSquared") -- add Engine² as a dependency

```

## Set up a development environment

1. Open the repository using [Visual Studio](https://visualstudio.microsoft.com/)
2. Execute `xmake project -k vsxmake -m "debug,release"` inside the root using a VS "Developer PowerShell"
3. Open the created VS Solution using [Visual Studio](https://visualstudio.microsoft.com/) (/vsxmake2022/EngineSquared.sln)
4. (Optional) Install Xmake VS extension
5. Build the solution
