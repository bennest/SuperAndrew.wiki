# Powering PCA9685

According to [this article](https://raspberrypi.stackexchange.com/questions/51615/raspberry-pi-power-limitations) the Raspberry Pi 3 can supply this much current through the 5V pin:

**There is no simple answer to this. You can roughly calculate;**

**_min of polyfuse rating (2.5A for PI3) and power supply rating,_**

**_less the current required by the Pi itself (~750mA for Pi3, although this will increase for heavy use),_**

**_less USB peripheral current,_**

**_less Camera Module (~250mA if fitted),_**

**_less HDMI port (~50mA),_**

**_less Display (if fitted),_**

**_less 3.3V current supplied to external devices (including GPIO)._**

So seems like we should be able to get ~1.5-2A out of it. Might be enough.