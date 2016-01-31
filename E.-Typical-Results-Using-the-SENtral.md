By now we have covered almost everything a user will need to know to use the EM7180 well. The last step is to hook it up to a microcontroller and get data out. While any microcontroller from an Arduino Uno to a Rasberry Pi will do, I recommend the [Teensy](www.pjrc.com/teensy) 3.2 designed by Paul Stoffregen, which is a small, [inexpensive ($17)](http://store.oshpark.com/products/teensy-3-1) board (hence the name Teensy) sporting an ARM Cortex M4 Freescale K20 Kinetis processor with lots of peripherals. The unique aspect of the Teensy is it can easily be programmed using an Arduino-like IDE. Here is how simply the Ultimate Sensor Fusion Solution can be interfaced with the Teensy:

![Teensy set up](https://cloud.githubusercontent.com/assets/6698410/12072258/c5f2d298-b08a-11e5-83ec-52011832a03c.JPG)

We have soldered machine pin headers onto the Ultimate Sensor Fusion Solution board for easy breadboard mounting. The GND and 3V3 output power from the Teensy powers the board, and the I2C port on Teensy pins 16/17 is connected to SCL/SDA of the board. That's all that is needed to get data out. One could also connect the SENtral interrupt pin to any other Teensy GPIO to tell the Teensy when new SENtral data is ready to be read. In the sketch discussed in the previous section, the Teensy simply reads the SENtral data at regular (relatively long) intervals and outputs the results to the serial monitor.

**EM7180 Results**

Here is what such results should look like upon power on:

![typical output](https://cloud.githubusercontent.com/assets/6698410/12698236/665ec872-c74c-11e5-81a0-e35a1fdb5e20.jpg)

First there is a simple I2C scanner function which identifies the EM7180 as an I2C device with address 0x28. The ROM and RAM versions of the EM7180 are read as well as the product ID and revision ID. The RAM version will return 0x00 if there is no configuration file loaded onto the EEPROM. 

Next the feature flags report which additional sensors are on the board. Actually, the SENtral reports if drivers for these sensors have been included in the configuration file. Without the drivers the SENtral cannot act as master to the sensors even if they are present on the master I2C bus. 

Next the parameter transfer process is used to first check the full-scale ranges of the accel, gyro, and magnetometer and then modify them as desired.

The SENtral reports that after initialization there are new accel, gyro, mag, and quaternion data ready to be read. This is exactly what one wants to see, since it indicates the SENtral is properly reading all of the motion sensors and that the sensor fusion engine is operating. The EM7180 sensor status = 0 means there is no error detected and the SENtral is operating in the normal mode. 

The actual sensor sample rates are printed to the serial monitor next. There are no surprises since we asked for rates that are accessible. 

The data shows all sensors reporting and the quaternions too. The quaternions from both the SENtral (Hardware) and open-source Madgwick sensor fusion algorithm (Software) are used to derive the Euler angles, which are printed as yaw, pitch, and roll. 

The rate reported is the time between Madgwick algorithm calls which serves as the time integration variable in the algorithm. The first rate reported is low because it reflects the first time the algorithm is called. Subsequent rates are well above 1 kHz, determined mostly by the processor speed. The SENtral register reads introduce almost no latency in the software sensor fusion.

It take a few seconds for the software fusion solution to asymptote to a stable value. This is especially true without the warm start when the dynamic calibration of the sensors has to begin from scratch. Once the SENtral is working the dynamic calibration can help to achieve impressive orientation accuracy. This is accomplished by moving the device in a figure eight motion to allow the magnetometer [response surface](https://github.com/kriswiner/MPU-6050/wiki/Simple-and-Effective-Magnetometer-Calibration) to be spherized. Also leaving the device motionless to allow the accel and gyro sensors a chance to calibrate. The warm start feature captures these calibrations so the device can start out already nearly fully calibrated from power on. With the sensors properly calibrated, how accurate of an absolute orientation solution can one expect?

**EM7180 Accuracy**

We will discuss the results from simple tests anyone can perform at home using the SENtral reference board and a host microcontroller running the program we just discussed. The great thing about such simple tests is that they can be performed in just a few minutes with any sensor fusion solution, including the one in your smart phone, and you can see rather quickly the value provided by the Ultimate Sensor Fusion Solution compared to everything else out there.

![Test results](https://d3s5r33r268y59.cloudfront.net/44691/products/thumbs/2015-12-03T05:03:27.742Z-EM7180MPU9250Test.jpg.2560x2560_q85.png)

Take a look at the plot above. I am plotting yaw, pitch, and roll in absolute degrees (North == 0) as a function of time in seconds. The first eighty seconds I am moving the breadboard containing the SENtral device and a Teensy 3.1 host microcontroller in a figure eight pattern to calibrate the magnetometer with the SENtral dynamic calibration routine. After this calibration and with the breadboard flat on a table, the pitch and roll are zero to within 1 degree at all times except near the end. The heading for both the Madgwick MARG open-source solution and the hardware sensor fusion solution of the SENtral start at about 45 degrees and change by about 90 degrees when I rotate the breadboard by ninety degrees on the table top after about 75 seconds. I continue to do this until the breadboard is back in its original orientation. You can see that the SENtral heading solution is incredibly stable after each rotation, while there is a bit more jitter for the Madgwick solution. The end result of this experiment is that the average heading change recorded by the SENtral was 90.4 degrees with a standard deviation of just 1.8 degrees (Try this with your cellphone!). Notice also, at the end, I changed the pitch and roll in sequence by about 45 degrees and the yaw was stable within my ability to manipulate the breadboard by hand. This is superb performance unmatched by any other sensor fusion solution of this size and price I am aware of. Yes, it is a somewhat crude test, but it shows what you should expect from a nearly ideal sensor fusion solution.

 The [warm start](https://github.com/kriswiner/Teensy_Flight_Controller/tree/master/WarmStart) capability allows you to calibrate the EM7180 once, store the results onto the on-board EEPROM, and subsequently start with the sensors fully calibrated (for similar environmental conditions) from the get go. The plot below shows the absolute heading (North == 0) output from the EM7180 as a function of time from power on. Notice there is no 80 second calibration step in the plot. The sensor bias calibration is taken from that stored in the EEPROM and the heading starts with proper calibration 17 seconds after the serial port is opened during which time the sensors are initialized and configured. This time can be reduced significantly simply by removing about ten seconds of delay built in for the user to be able to look at the screen during sensor initialization and configuration. The plot shows the results from three test runs separated by either several minutes in one case or one hour in another. This shows that the results maintain the two degree heading accuracy even without start up calibration. Two degree heading accuracy with no further calibration every time. What other sensor fusion solution can make the same claim?

![warm start](https://cloud.githubusercontent.com/assets/6698410/12532536/49725fd4-c1cb-11e5-871d-ead9b510d1d1.jpg)

**Is it sensor data or sensor fusion quality that matters?** Yes, but to answer this question better we designed an EM7180+LSM9DS0 reference board using the same basic design principles as discussed [here](https://github.com/kriswiner/EM7180_SENtral_sensor_hub/wiki/B.-SENtral-Reference-Design). In fact, the design is identical except that we replaced the MPU9250 with the LSM9DS0. It's as close a comparison as we could make it, and the results of testing are revealing.

Repeating the same simple right-angle turning test with the LSM9DS0 reference design produced the following results:

![LSM9DS0 Warm Start Test](https://cloud.githubusercontent.com/assets/6698410/12699779/4cbabfee-c77d-11e5-9fb5-2d5ac71ee2d5.jpg)

Notice that we have taken advantage of the warm start capability and, again, the SENtral orientation estimate is stable after just 17 seconds from power on. The same simple-minded right-angle turning test gives reproducible results after 360-degree turns, stable output, and overall looks pretty good. But looks can be deceiving! The average turn detected was 90.3 degrees with a standard deviation of 7.0 degrees. Ouch!

You can see the reason for this lackluster performance by examining the difference between the top two stair step positions, one near 210 and one near 310. Yes, this is closer to 100 degrees difference and means that for some orientations the magnetometer and/or accelerometer is not as accurate as we would wish.

Sensor fusion alone cannot save a jittery or biased data stream. The value of the SENtral is the dynamic calibration, magnetic anomaly detection, and low-power, fast sensor data fusion off-loaded from the host. But the input data stream matters, and here we see a pretty good reason why.

The EM7180 + MPU9250 produced pretty impressive results in these simple tests. The 1.8 degree standard deviation is low enough that we really need to improve the quality of the test apparatus to quantify just how good it can be.

What happens when we repeat these tests using a 5-axis mill stage where we can control the actual orientation much more precisely and accurately?

More to come...