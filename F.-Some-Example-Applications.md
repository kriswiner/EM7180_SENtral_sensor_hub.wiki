What good is a superior capability if there are no applications that really make use of it?

Here we will take a look at some ways the EM7180 sensor fusion solution is being used in real applications. Maybe you'll get some ideas about how you might use it!

First up is a 1 sq. inch custom Teensy (Kinetis MK20)-based flight controller for UAVs using the EM7180 + MPU9250 for inertial navigation.

Here's the top of the board:

![Board top](https://cloud.githubusercontent.com/assets/6698410/12998628/e7cac41c-d0fa-11e5-8077-20f9dbe05e62.jpg)

and the bottom of the board:

![board bottom](https://cloud.githubusercontent.com/assets/6698410/12998638/fdcc5d34-d0fa-11e5-91c9-c4b69495d27a.jpg)

The Teensy is on the bottom along with a 5 V boost converter to provide 5 V for the R/C radio and a 3.3 V LDO to provide power to the rest of the board. In use the board will be powered by a single-cell LiPo battery. The diodes, 5 V boost converter and LDO are all sized to provide a maximum of 450 mA of current even though the draw is likely to be much less than 50 mA at all times. The 450 mA capacity is required in case a wifi module is added.

The top of the board has an rgb led, an EM7180 sensor hub as master to a slave MPU9250 IMU and a slave BMP280 altimeter, and brushed DC motor drive circuitry.

The board has I2C, SPI, UART and 5 PWM pins broken out. The ports are useful for diagnostics and to add additional sensors or radios, and the PWMs for the R/C radio and to drive brushless motors without a design change.

In fact, the board is surprisingly general purpose since the motor driver and inertial navigation functions as well as the available ports for expansion allow it to serve a variety of applications. It would make a great robotics controller as well!