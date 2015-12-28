A good place to start in evaluating the SENtral is the hardware itself and how the SENtral interfaces with its slave sensors and the host microcontroller. Here is a diagram of the way the SENtral is intended to interface with these other devices taken from the EM7180 [datasheet](https://d3s5r33r268y59.cloudfront.net/datasheets/6282/2015-12-28-00-49-49/EMSentral_EM7180_Technical_Datasheet_v1_3.pdf):

![](https://cloud.githubusercontent.com/assets/6698410/12012827/e476fdc0-acbb-11e5-89df-b65732a6c6c0.jpg)

The SENtral uses two distinct I2C buses; it communicates with host via an I2C slave bus, and the slave sensors via an I2C master bus, where slave and master bus refers to whether the SENtral is either slave to the host or master to the sensors. Each bus requires its own I2C pullup resistors to hold the open-drain lines in a known state (HIGH) when there is no I2C traffic, allowing the next I2C address command to be executed without blocking the signal. For fast I2C (up to 400 kHz), 4K7 Ohm resistors are sufficient for up to seven slave sensors on the master bus.

The SENtral manages the slave sensors via the master I2C bus, and uses the sensor interrupts to indicate new sensor data is ready to be read by the SENtral and processed. The SENtral can operate with voltages between 1.6 and 3.3 V , a range including the 1.8 V typical for digital IO to minimize power usage and keep analog signals separate from relatively noisier digital ones. It is also possible (and convenient) to use 3V3 power for both the digital lines and all of the sensors and the SENtral, minimizing different power sources and simplifying the layout design. We shall see that even with mixed analog and digital circuitry we can achieve outstanding, low-jitter sensor fusion performance. But with a little more effort and a more complicated board design, such performance might be further improved.

The last feature of the layout is the interrupt line from the SENtral to the host, which allows the host to sleep or perform other tasks while the sensor data is gathered and processed by the SENtral, only requiring host attention when a new quaternion or heading solution is available as means to minimize power usage.

Let's look at an actual design using the EM7180, the MPU9250 accel, gyro, and magnetometer and the BMP280 barometer.

![](https://d3s5r33r268y59.cloudfront.net/44691/products/thumbs/2015-12-03T05:03:27.742Z-EM7180MPU9250.sch.jpg.855x570_q85_pad_rcrop.png)

You can recognize the two I2c buses from the ideal layout.

