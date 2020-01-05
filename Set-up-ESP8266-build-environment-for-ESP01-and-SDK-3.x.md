## Host
Create VM with Debian 10.2.0 (64-bit) ISO from [here](https://www.debian.org/distrib/netinst), using [VirtualBox](https://www.virtualbox.org/) or [VMWare](https://my.vmware.com/en/web/vmware/free#desktop_end_user_computing/vmware_workstation_player/15_0). The ESP tooling requires a 64-bit OS.

## Setup Basic User Permissions
Open terminal and run:
<pre>
su  
/sbin/adduser [your linux username] sudo  
</pre>
Restart Debian or the VM.

## Setup Folders
Open terminal and run:
<pre>
mkdir esp
cd esp
</pre>

## Download Toolchain
<pre>
wget https://dl.espressif.com/dl/xtensa-lx106-elf-linux64-1.22.0-100-ge567ec7-5.2.0.tar.gz  
tar -xvf xtensa-lx106-elf-linux64-1.22.0-100-ge567ec7-5.2.0.tar.gz  
rm xtensa-lx106-elf-linux64-1.22.0-100-ge567ec7-5.2.0.tar.gz
nano ~/.profile  
</pre>
Add line:
<pre>
export PATH="$PATH:$HOME/esp/xtensa-lx106-elf/bin"
</pre>
Type `Ctrl-O` to save, `ENTER` to accept filename, `Ctrl-X` to exit.  
In terminal, type:
<pre>
export PATH="$PATH:$HOME/esp/xtensa-lx106-elf/bin"
</pre>

## Install Prerequisites
<pre>
sudo apt-get install gcc git wget make libncurses-dev bison gperf python python-serial python-pip flex open-vm-tools  
pip install esptool click future pyparsing==2.3.1 pyelftools xlrd  
git clone https://github.com/espressif/crosstool-NG.git  
</pre>

## Clone AT Project
<pre>
git clone https://github.com/spugnut/esp-at  
</pre>

## Connect ESP/USB
Plug your ESP into a USB adaptor and connect to PC.
Forward the USB device to your VM.
In terminal, do:
<pre>
sudo chown [your linux username] /dev/ttyUSB0
</pre>

## Build AT Project
<pre>
cd esp-at  
make flash  
</pre>