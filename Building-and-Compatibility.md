## Intro
Currently, this script is only supports Linux and macOS. However, macOS support is somewhat supported. This will change in the future as I'm now working on macOS right now. Windows will most likely never be supported (Officially at least).

## Building

This guide will cover Linux and macOS (and possibly other *nix OSes). 


### For macOS 

Requirements
- Docker desktop
- QEMU (x86-64 version) 

Warning: You MUST have Docker Desktop running before you begin to build. Otherwise you'll receive an error.

To get started, start by opening the src directory and open the folder named "Docker". This is where youll find two subfolders called "nextspaceos" and nextspaceos-testing. I recommend going with choosing the "nextspaceos" one for a more stable experience.
Once you decide on the release you want to build, go ahead and right click and select the "Open folder in Terminal" option. You will be met a terminal screen. Then enter ./nextspaceos/create.sh or copy the create.sh. This may take a while for it to install packages and build the iso. After your done, you should find an ".iso" file in you home directory. 

After your done, you can run the iso in QEMU (Recommended) by entering the following command:

qemu-system-x86_64 -m 2G -cdrom /home/username/xxxxxxxxxxxxx.iso -accel hvf -cpu host (the "-accel hvf" flag is for acceleration so the VM will run faster)

Issues with building on macOS:

1. For some reason, the scripts will not build an HFS+ partition (for booting correctly on Macs) for some reason. I'm currently looking into the problem.


### For Linux

The instructions are almost (with the exception for installing Docker, QEMU, etc...) the same, so I may or may not work on instructions for this OS yet
 

### Installing it on Hardware

Coming soon...

