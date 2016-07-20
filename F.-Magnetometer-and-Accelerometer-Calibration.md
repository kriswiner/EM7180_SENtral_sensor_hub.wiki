By Greg Tomasch

**Introduction**

The ultimate sensor fusion solution (USFS) board provides superior attitude estimation by utilizing the EM Microelectronics EM7180 sensor fusion coprocessor. Although there are many different solutions available to provide high quality estimates of the pitch and roll Euler angles, it is still a difficult challenge to accurately estimate heading with respect to true north. The combination of the Invensense MPU9250 9DoF sensor solution and the EM7180 coprocessor provides an impressive step forward in heading estimation for real-world applications. The EM7180 uses an adaptive algorithm that is able to converge to a stable, accurate heading estimate in environments where ferromagnetic materials and stray magnetic fields are present.

However, to achieve optimal results it is necessary to properly compensate for sensor non-ideality and environmental variations. The EM7180 algorithm does an excellent job of measuring and compensating gyroscope biases automatically but it is necessary to orient the USFS board with respect to gravity under controlled test conditions to determine the scale and offset errors of the accelerometers. Furthermore, depending upon magnetometer non-ideality and environmental factors, it is necessary to move the USFS board in a controlled fashion for a significant period of time in order to “teach” the heading fusion algorithm to converge to the correct heading estimate.

Fortunately, the EM7180 has software capabilities to:

1. Correct for accelerometer scale and offset errors and automatically apply them to the accelerometer raw data streams.

2. Store the heading algorithm dynamic tuning parameters once the heading estimate has converged to the proper value AND reload these dynamic tuning parameters when the USFS board is restarted. Using this “Warm start” capability, it is not necessary to “re-teach” the algorithm at startup.

A software [sketch](https://github.com/kriswiner/EM7180_SENtral_sensor_hub/tree/master/WarmStartandAccelCal) for the Teensy 3.x MCU development board and Teensyduino IDE has been developed to perform these calibration functions and store the necessary data in the same I2C EEPROM containing the EM7180 coprocessor firmware. This calibration/compensation data can be recalled and loaded into the EM7180 at startup. The remainder of this document will instruct the user on how to use these features to obtain optimal results from the USFS board.

**Magnetometer Calibration and Warm Start**

As described in the previous section, this part of the procedure is to “teach” the EM7180’s algorithm to provide accurate heading estimation and store the algorithm’s calibrated state in the I2C EEPROM. It is assumed that the user has integrated the USFS board with a Teensy 3.x MCU board and has successfully loaded the test sketch using the Teensyduino IDE. 

a. Start the Teensy/USFS module and open a serial monitor window. The test sketch will go through the initialization sequence and then stop for user input.

![image 1](https://cloud.githubusercontent.com/assets/6698410/13199298/a59a18bc-d7d6-11e5-9b2d-0c3d98c50b49.jpg)

b. Send a “0” to not execute Warm Start (WS). If the WS parameters have never been saved before, sending a “1” will load corrupt random data into the EM7180 algorithm… Most likely causing it to halt execution.     

c. The serial monitor will indicate that the WS is not active and will stop again for user input regarding acceleration calibration.    

![image 2](https://cloud.githubusercontent.com/assets/6698410/13199311/e1fecaf0-d7d6-11e5-96bf-c3a0526bea20.jpg)

d. Send a “0” to skip accelerometer calibration… This will be addressed in the next section. The sketch will start regularly updating the monitor with data. Move the USFS board in the typical figure 8 motion and/or slow rotation until the heading (Hardware Yaw) data reported on the monitor accurately estimates the true heading. In the example below, the EM7180 heading estimate is 282.26 degrees E of N. When satisfied with the estimate, send a “1” over the serial interface to save the WS parameters in the I2C EEPROM.     

![image 3](https://cloud.githubusercontent.com/assets/6698410/13199317/041e48ea-d7d7-11e5-8516-525d770fb1cc.jpg)
 
e. Now that valid WS data is stored in the I2C EEPROM, power-cycle the Teensy/USFS module to restart it. Option “1” can now be selected to activate the Warm Start feature. It is suggested to do so and verify that the USFS board reports similar values upon restart as it did before being reset.     

**Accelerometer Calibration**

To provide optimal estimates of the pitch and roll Euler angles, it is necessary to calibrate the MPU9250’s accelerometers to compensate for scale and offset errors. This is accomplished by measuring the effect of gravity on each accelerometer while oriented orthogonal to the other two. This is done for both the parallel and anti-parallel orientations of each axis, for a total of six conditions. These six numbers are stored to the I2C EEPROM. If accelerometer calibration is active, these six numbers are transferred to the EM7180, which then calculates corrections to the internal scaling and offset parameters used to process the raw accelerometer data. So not only is the accuracy of the pitch and roll estimates improved, the raw accelerometer data reported by the EM7180 to the host MCU is corrected as well.      

As a practical matter, the acceleration calibration is executed six times (X,Y Z axes, parallel and anti-parallel to gravity). The calibration routine is aware which axis/condition is being measured and saves only the relevant data to the EEPROM. It is recommended that the user have an insulated fixture of some sort to hold the Teensy/USFS module steady for each of the six calibration conditions, examples of which are shown below.     
 
 ![image 4](https://cloud.githubusercontent.com/assets/6698410/13199323/33b47a98-d7d7-11e5-96a1-6470075666f0.jpg)

 ![image 5](https://cloud.githubusercontent.com/assets/6698410/13199331/6716330e-d7d7-11e5-8cff-9ae5fc4366d0.jpg)

 ![image 6](https://cloud.githubusercontent.com/assets/6698410/13199339/99d9736e-d7d7-11e5-9a93-9e4a9965b05e.jpg)
 
a. Hold the Teensy/USFS module in the insulated fixture. As before, start the sketch and open a serial monitor window. It is not important if WS is active or not; however, do not select WS unless valid WS parameter data has been saved to the I2C EEPROM. When prompted, select “0” to skip application of any previous accelerometer calibration data. IT IS IMPORTANT TO NOT APPLY ANY ACCELEROMETER CALIBRATION DATA PRIOR TO COLLECTING AND STORING NEW ACCELEROMETER CALIBRATION DATA. If this point is neglected, the resulting accelerometer calibration will be erroneous.     

![image 7](https://cloud.githubusercontent.com/assets/6698410/13199348/deeac8ea-d7d7-11e5-91db-3672cc5c376e.jpg)
 
b. Once the sketch is running and regularly updating the monitor with new data, align the USFS to gravity such that the two orthogonal accelerometers read less than +/-10mg. The closer the orthogonal accelerometers read to zero, the more accurate the results will be. IT SHOULD BE NOTED THAT IT IS NECESSARY FOR THE MPU9250 TO BE ABSOLUTELY STILL DURING CALIBRATION! If there are any sources of vibration present, they should be eliminated prior to calibration.    

![image 8](https://cloud.githubusercontent.com/assets/6698410/13199491/a30565a2-d7db-11e5-8513-0cc33d5564d6.jpg)
 
c. Send a “2” over the serial interface to collect the gravity data (in the screenshot above the USFS board is in the Z = +1g condition) and store it to the I2C EEPROM. Re-orient and USFS board for the remaining five conditions and collect/store the gravity data to the I2C EEPROM. The data for all six conditions can be collected and stored as the sketch continues to run. There is no need to re-start the sketch between calibration conditions.      

d. Once data for all six conditions have been collected and stored, power cycle the Teensy/USFS module to reset it. This time, when prompted regarding accelerometer calibration, send a “2” over the serial interface to apply the accelerometer calibration data. Once the data is fetched from the EEPROM, it is printed on the monitor. The absolute values of the data should be nominally in the vicinity of 2048cts; the maxima should be positive and the minima should be negative. In the event that any of the calibration values differ dramatically from +/-2048, repeat steps 1 – 3 of the accelerometer calibration procedure taking care of the alignment with respect to gravity and being sure not to disturb the USFS board during data collection.      

 ![image 9](https://cloud.githubusercontent.com/assets/6698410/13199528/19159004-d7dd-11e5-91d4-b8724f2f20f2.jpg)

e. Once the accelerometer calibration data is applied and the sketch is running, it is suggested to go back and orient the USFS board in the six calibration orientations and verify that the indicated acceleration values are closer to +/-1g. If it is desired to repeat the accelerometer calibration, remember that it is necessary to power cycle the Teensy/USFS module and restart the sketch so that applying the accelerometer calibration is NOT selected.    




