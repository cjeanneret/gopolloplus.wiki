# GoPolloPlus Wiki
## Building
```Bash
sudo apt install -y golang
sudo apt install -y gcc libgl1-mesa-dev xorg-dev git
git clone https://github.com/cjeanneret/gopolloplus
cd gopolloplus
go install .
```
It will then push a "gopolloplus" binary in ~/go/bin/