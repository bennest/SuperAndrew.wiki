# Powering PCA9685

According to [this article](https://raspberrypi.stackexchange.com/questions/51615/raspberry-pi-power-limitations) the Raspberry Pi 3 can supply this much current through the 5V pin:

> **There is no simple answer to this. You can roughly calculate;**
>
> min of polyfuse rating (2.5A for PI3) and power supply rating,
>
> less the current required by the Pi itself (~750mA for Pi3, although this will increase for heavy use),
>
> less USB peripheral current,
>
> less Camera Module (~250mA if fitted),
>
> less HDMI port (~50mA),100mA

>
> less Display (if fitted),
>
> less 3.3V current supplied to external devices (including GPIO).

So seems like we should be able to get ~1.5-2A out of it. Might be enough.

# Powering Servos

According to [this site](https://electronics.stackexchange.com/questions/246642/power-supply-circuit-for-powering-sg90-servo-how-to-handle-high-current-require) at 4.8V we have:

* Idle current: 5mA
* No load running current: 100mA
* Stall current: 700mA

So it seems like we _might_ be ok to run all the servos at the same time, if their _average_ current is 150-200mA. Let's give it a shot. This average current would have to include the current drawn by the servos' control pins, which would be connected to 5V PWM signals