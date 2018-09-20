### Estimating battery capacity using Voltage-Discharge rate
The battery Monitoring in MK32 is based on measuring the voltage of the battery  
and fitting the battery percent to a [voltage-discharge rate graph](https://learn.adafruit.com/li-ion-and-lipoly-batteries/voltages): 
<p align="center">
<img src="https://cdn-learn.adafruit.com/assets/assets/000/000/979/original/components_tenergydischarge.gif?1447976645" width="400" > 
</p>
* This is currently implemented using an approximation between max and cutoff voltage values.  
* It is important to note that for a better fit a table holding the voltage and corresponding battery percent would be better.

* This method of implementing battery monitoring is currently used with a 2C 3.7V LiPo Battery.  
* The battery is connected via a [voltage divider](https://learn.sparkfun.com/tutorials/voltage-dividers) to an analog pin on the ESP32 where R1= 47[kOhm] and R2=22[kOhm].  
<p align="center">
<img src="https://upload.wikimedia.org/wikipedia/commons/2/21/Resistive_divider2.svg" width="150" > 
</p>
* I have not tested the accuracy of this method.

### Adding battery monitoring to your keyboard
1. If you are using a 2C 3.7V LiPo Battery use a voltage divider as stated above to connect to an analog pin of your choice.
2. In order to enable battery monitoring uncomment `BATT_STAT` in [keyboard_config.h](https://github.com/Galzai/MK32/blob/master/main/keyboard_config.h).
3. Set `BATT_PIN` to the adc1 channel corresponding to your [selected gpio pin](https://docs.espressif.com/projects/esp-idf/en/latest/api-reference/peripherals/adc.html#_CPPv214adc1_channel_t).  
4. If you would like to modify the resistors and battery type please modify [battery_monitor.h](https://github.com/Galzai/MK32/blob/master/components/battery_monitor/battery_monitor.h) accordingly. Please make sure you have an understanding of what you are doing before doing so.
