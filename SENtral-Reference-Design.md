A good place to start in evaluating the SENtral is the hardware itself and how the SENtral interfaces with its slave sensors and the host microcontroller. Here is a diagram of the way the SENtral is intended to interface with these other devices.

![](https://cloud.githubusercontent.com/assets/6698410/12012827/e476fdc0-acbb-11e5-89df-b65732a6c6c0.jpg)

The SENtral uses two distinct I2C buses; it communicates with host via an I2C slave bus, and the slave sensors via an I2C master bus, where slave and master bus refers to whether the SENtral is either slave to the host or master to the sensors. Each bus requires its own I2C pullup resistors to hold the open-drain lines in a known state (HIGH) when there is no I2C traffic, allowing the next I2C address command to be executed without blocking the signal. For fast I2C (up to 400 kHz), 4K7 Ohm resistors are sufficient for up to seven slave sensors on the master bus.

