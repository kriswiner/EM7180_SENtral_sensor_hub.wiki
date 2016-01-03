A good place to start in evaluating the SENtral is the hardware itself and how the SENtral interfaces with its slave sensors and the host microcontroller. Here is a diagram of the way the SENtral is intended to interface with these other devices taken from the EM7180 [datasheet](https://d3s5r33r268y59.cloudfront.net/datasheets/6282/2015-12-28-00-49-49/EMSentral_EM7180_Technical_Datasheet_v1_3.pdf):

![](https://cloud.githubusercontent.com/assets/6698410/12012827/e476fdc0-acbb-11e5-89df-b65732a6c6c0.jpg)

The SENtral uses two distinct I2C buses; it communicates with the host via an I2C slave bus, and the slave sensors via an I2C master bus, where slave and master bus refers to whether the SENtral is either slave to the host or master to the sensors. Each bus requires its own I2C pullup resistors to hold the open-drain lines in a known state (HIGH) when there is no I2C traffic, allowing the next I2C address command to be executed without blocking the signal. For fast I2C (up to 400 kHz), 4K7 Ohm resistors are sufficient for up to seven slave sensors on the master bus.

The SENtral manages the slave sensors via the master I2C bus, and uses the sensor interrupts to indicate new sensor data is ready to be read by the SENtral and processed. The SENtral can operate with voltages between 1.6 and 3.3 V , a range including the 1.8 V typical for digital IO to minimize power usage and keep analog signals separate from relatively noisier digital ones. It is also possible (and convenient) to use 3V3 power for both the digital lines and all of the sensors and the SENtral, minimizing different power sources and simplifying the layout design. We shall see that even without separate analog and digital circuitry we can achieve outstanding, low-jitter sensor fusion performance. But with a little more effort and a more complicated board design, such performance might be further improved.

The last feature of the layout is the interrupt line from the SENtral to the host, which allows the host to sleep or perform other tasks while the sensor data is gathered and processed by the SENtral, only requiring host attention when a new quaternion or heading solution is available as a means to minimize power usage.

Let's look at an actual design using the EM7180, the MPU9250 accel, gyro, and magnetometer and the BMP280 barometer.

![](https://cloud.githubusercontent.com/assets/6698410/12013154/d1f6072c-acc5-11e5-9e3d-5815e329f337.jpg)

You can recognize the two I2c buses from the ideal layout. You can see the interrupt lines from the MPU9250 to the EM7180 and from the EM7180 to the host via one of the through-hole jumpers on the edge of the board. The MPU9250 has only one interrupt for both the accel and gyro instead of one or more dedicated interrupts for each of the three embedded sensors in some devices. And the magnetometer has no interrupt so its data ready state is discovered by the SENtral polling the magnetometer data ready bit in the AK8963 status register (same procedure for the BMP280 pressure sensor as well, which also has no interrupt). 

The MPU9250 I2C address is chosen to be 0x68 by tying the SDO line to GND. Similarly, to make pcb board construction by conventional (inexpensive) means possible, the SDO pin (C3) of the SENtral is tied to GND to set its I2C address as 0x28. The BMP280 has its SDO pin tied LOW for layout convenience so its I2C address is 0x76. With more sophisticated (expensive) manufacturing techniques requiring via-in-pad methods for the EM7180 chip-scale chip package, it would be possible to choose either 0x28 or 0x29 for the SENtral I2C address by external TTL signal so that multiple boards could be addressed in the same application. Given the extra cost and design difficulty, it is easier to use an [I2C Multiplexer](https://www.tindie.com/products/onehorse/tca9548a-i2c-multiplexer/) if this is desired.

In addition to bypass and filtering capacitors, there is another device in the actual schematic missing from the ideal one. This is an I2C EEPROM, the [M24512DFC](http://www.st.com/web/en/resource/technical/document/datasheet/CD00251873.pdf) EEPROM by ST Microelectronics to be exact. Its purpose is to store the ~24 kbyte configuration file that tells the SENtral which sensors it is to manage, what their orientations are, etc. The configuration file can be downloaded from the host to the SENtral directly each time the SENtral is powered on but it is much more convenient to store it on the EEPROM so the SENtral can fetch it automagically when the EM7180 is initializing. 

And this reaches an important point: the SENtral is not a complete solution by itself. In addition to the slave sensors from which the SENtral has to receive data, the SENtral has to be initialized and configured by a host and must have a host to send the processed data to. We will discuss this further in the next section.

Continuing with the hardware design and layout discussion, the other advantage of having an on-board EEPROM is the extra memory (only ~24 kbytes out of the available 64 kbytes are used for the configuration file) that can be used to store user application data and to enable warm start. Since the SENtral performs dynamic calibration and Kalman filter optimization it is convenient to store the calibrated and optimized algorithm parameters so the next time the EM7180 is powered on it can start already reasonably optimized for similar conditions and environments. This takes very little memory (about 200 bytes) but saves valuable time especially in use cases where the device is repeatedly turned on and off, like in robotic and UAV applications.

Because the SENtral device package itself is very small, we have chosen the other components for 1) their performance and 2) small size as well. The [SENtral reference design](https://www.oshpark.com/shared_projects/bh0BILXD) is comfortably realized on an 0.35 square inch (0.71 in x 0.51 in) four-layer pcb with all SENtral GPIOs broken out to edge headers for connection to other sensors if desired. Since the SENtral is sensor agnostic, it is possible to connect the EM7180 to new motion sensors by changing the configuration file. While it is not expected that the typical user will need to do this, it does provide a certain amount of flexibility lacking in other hardware sensor fusion solutions.

The master I2C bus is broken out to edge connections so the SENtral can be directly bypassed rather than relying on the internal SENtral bypass switch via the slave I2C bus, or so the function of the sensors and EEPROM on the SENtral master bus can be tested in case something goes wrong with the SENtral itself.

The board layout attempts to use good capacitive bypass filtering on the power lines and to keep the digital lines on the bottom of the four layers. Here is the layout front and back:

![Front of Reference Design](https://644db4de3505c40a0444-327723bce298e3ff5813fb42baeefbaa.ssl.cf1.rackcdn.com/1377b034ff68b0b59d08299309d48858.png)![Back  of Reference Design](https://644db4de3505c40a0444-327723bce298e3ff5813fb42baeefbaa.ssl.cf1.rackcdn.com/11b29328c763d18a5c367a8b81967092.png)

You can see how the I2C bus to the host is a short connection from the SENtral to the edge through-holes marked SDA and SCL. The SENtral master bus travels from the SENtral to the MPU9250 to the EEPROM and then to the BMP280 barometer mostly on the back side of the board farthest away from the sensors and their analog power sources. Furthermore, we have included copper exclusion regions on the top layer directly below the pressure sensor and on all layers underneath the MPU9250 to minimize coupling of the board currents to the magnetometer. This is standard practice for MEMS sensors and magnetometers. 

Here are the four layers showing the signal carrying traces on the top and bottom layers and power and ground planes in between:

![SENtral Reference Design Circutry](https://cloud.githubusercontent.com/assets/6698410/12013427/645ae4de-accb-11e5-8d94-5be115da349f.jpeg)

_Signal carrying traces top and bottom_

![Top layer](https://cloud.githubusercontent.com/assets/6698410/12013429/6ab912b0-accb-11e5-8ee3-1255a1b74021.jpeg)

_Top layer signal plane_

![layer 2 GND plane](https://cloud.githubusercontent.com/assets/6698410/12013432/717ea31c-accb-11e5-94c5-a50e84dbf9f6.jpeg)

_Layer 2 GND plane_

![Layer 3 3V3 power plane](https://cloud.githubusercontent.com/assets/6698410/12013433/773591bc-accb-11e5-92db-caeb04b0b300.jpeg)

_Layer 3 3V3 power plane_

![Layer 4 signal plane](https://cloud.githubusercontent.com/assets/6698410/12013435/7adbec3a-accb-11e5-8be4-f9dbaad8b8c5.jpeg)

_Layer 4 signal plane_

I hope the attempt to separate the noisy digital I2C master bus from the top analog power pins and the attempt to isolate the MPU9250 from magnetic interference on this small board is obvious. That this board can routinely achieve better than 2 degree heading accuracy after proper calibration is evidence of sufficient success.

Notice that the MPU9250 is placed in the exact center of the board; this means that rotations will not be misinterpreted as accelerations thereby minimizing data error. The board is sized to fit directly onto a [Teensy](www.pjrc.com/teensy) 3.X microcontroller, which has a 96 MHz ARM Cortex M4 processor with plenty of peripherals but is as easy to use as any Arduino controller. It makes an ideal host microcontroller for the SENtral. The reference board can be used with almost any microcontroller, just remember the sensors and the SENtral are 2.4 v - 3.3 V only. **Do not use this board with a 5 V microcontroller without the appropriate [logic level translation](https://www.tindie.com/products/onehorse/lsf0108-logic-level-translator/)!**

In the next sections we will look at the configuration file and how to load it onto the EEPROM, the host program required to initialize and configure the SENtral, and what kind of results one should expect.