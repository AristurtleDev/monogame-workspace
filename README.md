## AristurtleDev MonoGame Workspace

This repository is just my personal workspace I use when working on the MonoGame Framework

## Structure

- `MonoGame.Workspace.slnx`: The solution file I load in Visual Studio or VSCode.  The solution file contains each of the managed platforms (DesktopGL and WindowsDX) as well as the native platforms (WindowsDX12, Vulkan, OpenGL) organized into their own solution directories
- `monogame-framework-tests/`: This directory contains a project used to visually test various things between each of the platform types.  There is a core project that contains the main game code, then individual platform projects that to run it for that platform. The content is built using the new content builder project setup
- `monogame/`: This is a git submodule that contains my fork of the MonoGame Framework. **If you are going to use this workspace as your own, it is advised for you to create your own MonoGame fork and update the submodule here to your fork**.

## License
- MonoGame is licensed Microsoft Public License (Ms-PL).  You can find the full license text in [monogame/LICENSE.txt](./monogame/LICENSE.txt)
- `monogame-framework-tests` was initially created by [Tom Spilman](https://github.com/tomspilman) and modified into a multiplatform project with the content builder project setup by me.  Until such time as a license can be attached, it is currently in a private access repository