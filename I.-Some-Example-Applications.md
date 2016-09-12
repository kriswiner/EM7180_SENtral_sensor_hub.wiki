What good is a superior capability if there are no applications that really make use of it?

Here we will take a look at some ways the EM7180 sensor fusion solution is being used in real applications. Maybe you'll get some ideas about how you might use it!

**First up** is a 1 sq. inch custom Teensy (Kinetis MK20)-based flight controller for UAVs using the EM7180 + MPU9250 for inertial navigation.

Here's the top of the board:

![Board top](https://cloud.githubusercontent.com/assets/6698410/12998628/e7cac41c-d0fa-11e5-8077-20f9dbe05e62.jpg)

and the bottom of the board:

![board bottom](https://cloud.githubusercontent.com/assets/6698410/12998638/fdcc5d34-d0fa-11e5-91c9-c4b69495d27a.jpg)

The Teensy is on the bottom along with a 5 V boost converter to provide 5 V for the R/C radio and a 3.3 V LDO to provide power to the rest of the board. In use the board will be powered by a single-cell LiPo battery. The diodes, 5 V boost converter and LDO are all sized to provide a maximum of 450 mA of current even though the draw is likely to be much less than 50 mA at all times. The 450 mA capacity is required in case a wifi module is added.

The top of the board has an rgb led, an EM7180 sensor hub as master to a slave MPU9250 IMU and a slave BMP280 altimeter, and brushed DC motor drive circuitry.

The board has I2C, SPI, UART and 5 PWM pins broken out. The ports are useful for diagnostics and to add additional sensors or radios, and the PWMs for the R/C radio and to drive brushless motors without a design change.

In fact, the board is surprisingly general purpose since the motor driver and inertial navigation functions as well as the available ports for expansion allow it to serve a variety of applications. It would make a great robotics controller as well!

**What the above board** lacks is embedded connectivity and the next example, similar in purpose, makes up for this deficiency. It is a very small (0.7 x 1.2 in), light (1.1 g) [ESP8266 Flight Controller](https://www.tindie.com/products/onehorse/esp8266-flight-controller/) on an 0.5-mm-thick four-layer pcb sporting an 80 MHz Tensilica MCU with an embedded wifi stack allowing real-time telemetry while the UAV is in flight. 

![](https://d3s5r33r268y59.cloudfront.net/44691/products/thumbs/2016-07-12T03:42:56.080Z-ESP8266FC.top.4.jpg.855x570_q85_pad_rcrop.jpg)

This is extremely useful for tuning the flight parameters as well as diagnosing vibration and other flight control issues. 

The flight control navigation depends on the EM7180 quaternions again using the MPU9250 as the source of the underlying IMU data but this time coupled with the MS5637 altimeter, which the EM7180 is also managing. In fact, having the altimetry data available inside the EM7180 allows additional fusion of the pressure data with the accelerometer data to obtain a drift-stabilized altitude estimation that allows altitude hold accurate to one or two feet even in very small (<50 g) UAVs!

**Moving away** from flight controllers, the next application is a Spelunker's Aid with the fanciful name of _Lavinia_. 

![](https://cloud.githubusercontent.com/assets/6698410/16780254/b671fd7a-482a-11e6-841b-c07306ceb3ab.jpg)

_Lavinia_ is a 40 mm x 40 mm four-layer pcb with a 3V3 boost converter intended to allow power from two AA batteries, an EM7180 plus BMI160 combination accel/gyro and RM3100 magnetometer for absolute orientation and nRF51822 for BLE communication of the orientation to the user's smartphone. The idea is for the spelunker to wear _Lavinia_ mounted inside or on the helmet to provide real-time orientation to a hand-held smart phone in the absence of communication to the outside world. Lavinia is part practical tool and part development board since there are plenty of nRF51 GPIOs exposed on the board edge to allow addition of other sensors, etc for customization for particular use cases.

From the quite large to the very small, the **EM7180 Nano Board** is for wearable applications requiring motion sensors to keep track of human, animal, or robotic limbs and appendages. The ~10 mm x 10 mm pcb has edge castellations for soldering thin (30 gauge) copper wires to connect to a central host node. This particular example uses the MPU9250 9 DoF motion sensor; no pressure sensor is included on the board for the smallest possible size.

![NanoBoard.v01](https://cloud.githubusercontent.com/assets/6698410/17199666/69f0f4d2-5433-11e6-8ce5-75ac3a8f7674.jpg)

This version has the usual EM7180 I2C address of 0x28 so an I2C multiplexer like the TCA9548A has to be used if more than one is needed to track subject motion, as is likely. Another version breaks out the EM7180 address pin so multiple EM7180 Nano Boards could be used without an I2C multiplexer  at the expense of an extra wire for toggling the address pin. Having an accurate absolute orientation solution from each Nano Board makes it easier to collate the motion from disparate sensors and relate the various orientations to a common reference frame.

Next up is a small (1 inch x 1.5 inch) device for **motion and asset tracking**.

![ESP8285_Motion_tracker](https://cloud.githubusercontent.com/assets/6698410/18418906/01d84ad6-7804-11e6-9bb0-1e6b8e0aa8ff.jpg)

It uses a UBLOX CAM M8Q GNSS module for concurrent GPS/GLONASS position and velocity and the EM7180 for orientation and dead reckoning to fill in the gaps when GPS is unavailable (tunnels, urban canyons, etc). The GPS and IMU are managed by an ESP8285 with embedded wifi so the data can be streamed to a server or smart device. The ESP8285 sports an 80 MHz Tensilica core and is a small, cheap, and easy-to-program MCU perfect for low-cost embedded applications. In this case, the device serves as a platform for motion detection and tracking to monitor high-value assets in transit or any kind of moving vehicle from autos to quadcopters.