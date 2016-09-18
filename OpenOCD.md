## OpenOCD

### Download

	$ sudo apt install libtool build-essential autoconf libftdi-dev libftdi1-2 libusb-1.0.0	
	$ git clone git://git.code.sf.net/p/openocd/code openocd-code

### Compile

	$ cd openocd-code
	$ ./bootstrap
	$ ./configure --enable-maintainer-mode --enable-ftdi --enable-legacy-ft2232_libftdi
	$ make
	$ sudo make install

### Setup udev

	$ sudo sh -c 'echo SUBSYSTEMS==\"usb\", ATTRS{idVendor}==\"15ba\", ATTRS{idProduct}==\"002b\", MODE:=\"0666\" > /etc/udev/rules.d/49-ftdi2232-libftdi.rules'
	$ sudo service udev restart
