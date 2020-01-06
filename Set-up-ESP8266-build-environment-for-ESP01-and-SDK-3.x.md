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
Optionally, plug your ESP into a USB adaptor and connect to PC. Capture or forward the USB device to your VM. In terminal, do:
<pre>
sudo chown [your linux username] /dev/ttyUSB0
</pre>
If you run in a VM, you may need to repeat some of these steps every time you unplug or replug your ESP USB adaptor.

## Build AT Project
<pre>
cd ~/esp/esp-at  
make flash  
</pre>
The first time you build, the Espressif IoT Framework Configuration utility will run (note that this may give a build error if the screen resolution is too small). It is primed with the correct defaults for a 1 Mbit ESP-01, so save the file, then exit. The build will continue.

After a successful build, `make` will proceed with trying to flash your device. If you don’t have an ESP plugged in and set to programming mode this will fail, but that's ok. You may skip to the [Generate a Single Factory Binary](#generate-a-single-factory-binary) section to create a factory binary that you can manually flash, at a later date or in a different OS.

Next time you run `make flash` you will start flashing your device straight away.

## Rebuild AT Project
To pick up the latest source code and create a new build, do:

<pre>
cd ~/esp/esp-at  
make clean  
make flash  
</pre>

## Generate a Single Factory Binary
It is often advantageous to generate a single binary containing every address to be updated on the ESP device, rather than feeding the flash tool with a list of individual binaries and addresses. 

To do this, do the following:
<pre>
cd ~/esp/esp-at  
make print_flash_cmd | tail -n 1 > build/download.config  
make factory_bin  
</pre>

This will create a file at `~/esp/esp-at/build/factory/factory_ESP_01.bin` or similar, which you can rename to something suiting your version naming conventions, and flash with `esptool.py` in linux or Windows using the following:

<pre>
python esptool.py --chip esp8266 --port [your serial port name] --baud 115200 --before default_reset --after hard_reset write_flash -z --flash_mode dio --flash_freq 26m --flash_size 1MB 0x0000 factory_ESP_01.bin  
</pre>
