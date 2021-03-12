# GoPolloPlus Wiki
## Building on Linux
```Bash
sudo apt install -y golang
sudo apt install -y gcc libgl1-mesa-dev xorg-dev git
git clone https://github.com/cjeanneret/gopolloplus
cd gopolloplus
go install .
```
It will then push a "gopolloplus" binary in ~/go/bin/


## MacOS
Installing Go and building the project is similar on MacOS to Linux, with a few notable differences:

There is *no need* to install gcc or the libgl1-mesa-dev and xorg-dev libraries required by [Fyne](https://fyne.io) - the GUI builder for Go, but you will need the Xcode command line tools.

### Setup and Build the Project
1. Download the [MacOS GoLang Installer Pkg](https://golang.org/dl/)
2. Install Xcode command line tools
`xcode-select --install`
3. Clone the project
`git clone https://github.com/cjeanneret/gopolloplus`
4. Change into the gopolloplus directory, and run `go install .`
If the system complains about dependencies - you may need to get them manually with `go get .`

### Find the Unique Serial Device ID
1. Plug in the FDF Console to USB
2. List the /dev/tty.usbserial* files - take note

### Create a Config file
1. Copy the configs/config.sample.ini to config.ini
2. Set the serial device from above for the "socket"  

Run the app -> `./gopolloplus -c <config_file_name>` 

