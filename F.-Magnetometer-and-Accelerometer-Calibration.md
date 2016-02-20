By Greg Tomasch

**Introduction**

The ultimate sensor fusion solution (USFS) board provides superior attitude estimation by utilizing the EM Microelectronics EM7180 sensor fusion coprocessor. Although there are many different solutions available to provide high quality estimates of the pitch and roll Euler angles, it is still a difficult challenge to accurately estimate heading with respect to true north. The combination of the Invensense MPU9250 9DoF sensor solution and the EM7180 coprocessor provides an impressive step forward in heading estimation for real-world applications. The EM7180 uses an adaptive algorithm that is able to converge to a stable, accurate heading estimate in environments where ferromagnetic materials and stray magnetic fields are present.

However, to achieve optimal results it is necessary to properly compensate for sensor non-ideality and environmental variations. The EM7180 algorithm does an excellent job of measuring and compensating gyroscope biases automatically but it is necessary to orient the USFS board with respect to gravity under controlled test conditions to determine the scale and offset errors of the accelerometers. Furthermore, depending upon magnetometer non-ideality and environmental factors, it is necessary move the USFS board in a controlled fashion for a significant period of time in order to “teach” the heading fusion algorithm to converge to the correct heading estimate.

Fortunately, the EM7180 has software capabilities to:
1.	Correct for accelerometer scale and offset errors and automatically apply them to the accelerometer raw data streams
2.	Store the heading algorithm dynamic tuning parameters once the heading estimate has converged to the proper value AND reload these dynamic tuning parameters when the USFS board is restarted. Using this “Warm start” capability, it is not necessary to “re-teach” the algorithm at startup
A software sketch for the Teensy 3.x MCU development board and Teensyduino IDE has been developed to perform these calibration functions and store the necessary data in the same I2C EEPROM containing the EM7180 coprocessor firmware. This calibration/compensation data can be recalled and loaded into the EM7180 at startup. The remainder of this document will instruct the user on how to use these features to obtain optimal results from the USFS board.

**Magnetometer Calibration and Warm Start**
As described in the previous section, this part of the procedure is to “teach” the EM7180’s algorithm to provide accurate heading estimation and store the algorithm’s calibrated state in the I2C EEPROM. It is assumed that the user has integrated the USFS board with a Teensy 3.x MCU board and has successfully loaded the test sketch using the Teensyduino IDE. 

1.	Start the Teensy/USFS module and open a serial monitor window. The test sketch will go through the initialization sequence and then stop for user input

![start up](https://cloud.githubusercontent.com/assets/6698410/13199203/9b74245c-d7d3-11e5-9324-e24e2f51f48a.jpg)

2.	Send a “0” to not execute Warm Start (WS). If the WS parameters have never been saved before, sending a “1” will load corrupt random data into the EM7180 algorithm… Most likely causing it to halt execution
3.	The serial monitor will indicate that the WS is not active and will stop again for user input regarding acceleration calibration…

![image 2](https://cloud.githubusercontent.com/assets/6698410/13199225/649991c8-d7d4-11e5-88f1-36d3be07788c.jpg)

