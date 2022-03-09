## Intro
Currently, this script is only supports Linux and macOS. However, macOS support is somewhat supported. This will change in the future as I'm now working on macOS right now. Windows will most likely never be supported (Officially at least).

## Building

This guide will cover Linux and macOS (and possibly other *nix OSes). 


### For macOS 

Requirements
- Docker desktop
- A text editor (The built in TextEdit app can work)
- Qemu (x86-64 version) 

Warning: You MUST have Docker Desktop running before you begin to build. Otherwise you'll receive an error.

To get started, start by opening the src directory and open the folder named "Docker". This is where youll find two subfolders called "nextspaceos" and nextspaceos-testing. I recommend going with choosing the "nextspaceos" one for a more stable experience.
Once you decide on the release you want to build, go ahead and right click and select the "Open folder in Terminal" option. You will be met a terminal screen. Then enter ./nextspaceos/create.sh or copy the create.sh

