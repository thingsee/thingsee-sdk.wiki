The following instructions are for Ubuntu 16.04.1 LTS.
# Pre-requisites
```
sudo apt install git
```

# Install GNU ARM Embedded Toolchain
```
sudo apt install gcc-arm-none-eabi
```
 
# Fetch the source code
```
git clone https://github.com/thingsee/thingsee-sdk.git
```

# Build the firmware
```
cd nuttx/tools/
./configure.sh haltian-tsone/retail
cd ..
make
```

# Debug
## Install eclipse
```
sudo apt install eclipse-cdt
```

## Eclipse and JTAG
```
sudo apt install openocd
```

## Serial console

# HOWTO
## Enable traces
## Flash using JTAG
## Flash using SD card