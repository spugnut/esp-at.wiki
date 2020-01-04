Host
Create VM with Debian 10.2.0 ISO
Set up basic user permissions
Open terminal and run:
su
/sbin/adduser [your linux username] sudo
RESTART BOX
Set up folders
Open terminal and run:
mkdir esp
cd esp
Download toolchain
wget https://dl.espressif.com/dl/xtensa-lx106-elf-linux64-1.22.0-100-ge567ec7-5.2.0.tar.gz
tar -xvf xtensa-lx106-elf-linux64-1.22.0-100-ge567ec7-5.2.0.tar.gz
rm xtensa-lx106-elf-linux64-1.22.0-100-ge567ec7-5.2.0.tar.gz
nano ~/.profile
add line:
export PATH=”$PATH:$HOME/esp/xtensa-lx106-elf/bin”
Ctrl-O, “Y”, Ctrl-X
Run:
export PATH=”$PATH:$HOME/esp/xtensa-lx106-elf/bin”

Install pre-reqs
sudo apt-get install gcc git wget make libncurses-dev bison gperf python python-serial python-pip flex open-vm-tools
pip install esptool click future pyparsing==2.3.1 pyelftools xlrd
git clone https://github.com/espressif/crosstool-NG.git
Clone AT project
git clone https://github.com/spugnut/esp-at
cd esp-at
make flash
