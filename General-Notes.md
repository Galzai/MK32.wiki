### Making a Keyboard
* For handwiring your keyboard you check out [cribbit's guide](https://geekhack.org/index.php?topic=87689.0).
* For manufacturing PCB's you can check out the [ruiqimao's guide](https://github.com/ruiqimao/keyboard-pcb-guide). 
Please note that the guide refers to Atmega32u4 based keyboard, make sure you properly understand the modifications required in order to use an ESP32.
* [Reference for different ESP32 modules](http://esp32.net/#Hardware) - For basic mostly plug and play modules check out the "Development Boards/Modules" section (I personally have experience with the Wemos modules.
* [Keyswitch comparison](https://mechanicalkeyboards.com/mechanical_switches.php)


### General resources
* [HID descriptors](https://eleccelerator.com/tutorial-about-usb-hid-report-descriptors/)
* [The keyboard matrix](http://blog.komar.be/how-to-make-a-keyboard-the-matrix/)
* [r/MechanicalKeyboards](https://www.reddit.com/r/MechanicalKeyboards/)

### Notes
* On Linux, if you are modifying the HID descriptor, or any BLE related component (After the device has already been paired)- after re-flashing if you are having problems receiving reports or have, disconnections you can try to manually remove the keyboard from bluetooth devices: 
first navigate to `/var/lib/bluetooth` and see if you can find your devices mac address.  
after that do:  
`cd /var/lib/bluetooth`  
`$ rm -rf 00:12:AA:EE:01` <- replace with your keyboard's MAC address.
* If you are using an lolin32 lite clone from aliexpress, check if your board [fails to terminate battery charging](https://www.youtube.com/watch?v=a9f9vHjQSfQ).
* If have updated your esp-idf, make sure to `make clean` before flashing your board.
