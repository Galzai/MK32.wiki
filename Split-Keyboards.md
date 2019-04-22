## Split Keyboards
The simplest way to create a split board is to simply create two individual boards, each with the keymap corresponding to it.
 At the moment this method is better in regards to battery consumption.

## Split Keyboards with ESPNOW
Another option for split boards is the usage of ESP-NOW, this method is more power-hungry but behaves as a single pad and does not require pairing two different pads. 

### Pad communication  
* MK32 Currently supports split keyboard with 2 different pads (should support up to ~10 in the future).  
* A Pad defined as the "Master Pad" receives reports from a "Slave Pad" via the [ESP-NOW](https://docs.espressif.com/projects/esp-idf/en/latest/api-reference/wifi/esp_now.html) Protocol.  
* The "Master Pad" itself communicates with the host via BLE.

### Making a split keyboard
* It is currently required for slave pads to have the MAC address of the Master Pad manually set.  
* In order to obtain the MAC adress [simply flash the "Master Pad" and use the serial monitor](https://github.com/Galzai/MK32/wiki/Building-and-flashing), it will be printed as "DEVICE MAC ADDRESS". 
* Before flashing the slave pads enter your master pad's MAC Address in [/components/espnow/espnow_send.c](https://github.com/Galzai/MK32/blob/master/components/espnow/espnow_send.c). 

