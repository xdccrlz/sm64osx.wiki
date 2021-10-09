This page will explain you how to build sm64osx. Please note that a Mac or MacOS virtual machine is required for this process. This process is very tedious and requires a lot of steps, so please follow each step carefully to get this working correctly.

Prerequisites

First of all you need to install homebrew. Open Terminal and put:
``/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"``. 
If you make it first time Command line tools installed automatically, if not — put in the terminal:
``xcode-select --install``. 
Install brew packages:
``brew install make mingw-w64 gcc sdl2 pkg-config glew glfw3 libusb audiofile git python3``. 

Building sm64osx

Clone sm64osx:
``git clone https://github.com/xdccrlz/sm64osx.git``. 
Change directory to sm64osx and place your copy of SM64 (baserom.version.z64) inside sm64osx. Run:
``./osxsetup.sh``. 
If all went smoothly, there will be no errors and you should hear "it’s me Mario!"
If not, make sure to go over the steps again with the error you received in mind. To compile used some [build options](https://github.com/sm64pc/sm64ex/wiki/Build-options), but for compatibility purposes must be used simply:
``gmake OSX_BUILD=1 VERSION=us``. 

Closing Statement

This is the first time I've done any sort of OSX development at all, but this is worked for me after trial and error. This project was tested on iMac14 and iMac17 with macOS Mojave, MacBook Pro 15 Retina 2012 with macOS Mojave and Monterey beta 9, MacBook Pro 16 2019 with macOS Monterey beta 9. If you have any suggestions, please let me know so I can make improvements to the build process. Thank you and happy sm64-ing!