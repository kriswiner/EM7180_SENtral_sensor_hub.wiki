We have mentioned that the SENtral needs to load a ~24 kbyte configuration file typically by reading it from the on-board EEPROM upon power on. But what is in the configuration file and how does it get onto the EEPROM? 

The SENtral is sensor agnostic, meaning that it can take data from almost any accelerometer, gyro, magnetometer, and barometer and provide host-readable (_i.e._, I2C register readable) heading, gravity, altitude, etc. estimations using its sensor fusion filtering algorithms. The power of having this flexibility comes at the price of having to construct and load a configuration file into the on-board EEPROM. The configuration file tells the SENtral which sensors it is to manage, what are their I2C addresses and orientations, which SENtral GPIO pins are connected to which sensor interrupts, _etc_. The EM7180-based sensor fusion solutions delivered to users already have this configuration file on the EEPROM and most users will not have to pay any attention to it; the SENtral will just work. However, for users that want to understand a little about what is going on under the hood and for any that might want to modify the configuration file, the following explanations will be of interest.

The configuration file construction and loading is discussed in detail in the EM7180 [datasheet](https://d3s5r33r268y59.cloudfront.net/datasheets/6282/2015-12-28-00-49-49/EMSentral_EM7180_Technical_Datasheet_v1_3.pdf); we will augment the information available there with some examples and extended explanations.

Firstly, let's look at the configuration file structure. From the data sheet:

![configuration file format](https://cloud.githubusercontent.com/assets/6698410/12068726/9271480e-afc8-11e5-9dfa-b0528e89cf2e.jpg)

we see that the configuration file format is a series of bytes corresponding to the information required by the SENtral to properly function. The first two bytes for all EM7180 configuration files are 0x2A and 0x65, which is simply a label signifying an EM7180 configuration file. Next comes two bytes telling the SENtral whether to execute the "programming" read from the configuration file and at what speed to run the I2C bus. Then follows a checksum to confirm the integrity of the configuration file data, and then the configuration file data proper. Here are the first few bytes of a configuration file for the Ultimate Sensor Fusion Solution coupling the EM7180 with the MPU9250 IMU and the MS5637 barometer:

![USFS config file](https://cloud.githubusercontent.com/assets/6698410/12068729/b005d5d8-afc8-11e5-9cec-f5ab46f04e5c.jpg)

You can see the first two bytes correspond to the magic bytes 0x2A and 0x65, as they should. The next byte tells the SENtral to execute the EEPROM instructions after uploading (0x00), and the fourth byte (0x12) contains the SENtral ROM version 0xE69 via bit 4 (confirmed by SENtral I2C register read) and tells the SENtral that the speed of the I2C bus is 400 kbits/s via bit 1. 

When the SENtral is powered on, it reads the configuration file from the EEPROM automatically and it is possible to confirm the ROM and RAM versions from SENtral register reads by the host:

![SENtral output after EEPROM read](https://cloud.githubusercontent.com/assets/6698410/12068912/af28d836-afcd-11e5-9fc2-e0311e59e1c6.jpg)

There is a very useful tool called the [SENtral Configuration Tool](https://www.emdeveloper.com/?page_id=105) available (registration required) at the SENtral toolkit (Library) link on the www.emdeveloper.com website. The tool doesn't yet cover all of the sensors that can be used with the SENtral (for which drivers have been written) but this should be updated soon. The tool allows the configuration file to be generated upon input of a bit of information including the I2C address of each of the accelerometer, gyro, and magnetometer devices present for the SENtral to manage, SENtral GPIO pins corresponding to the sensor interrupts as well as the "calibration" matrices. The "calibration" matrices are misnamed since the information conveyed by these matrices is the relative orientation of the sensors. This is covered in the datasheet also, but let's take a closer look, since it is crucial to get this right for the SENtral to achieve its optimal accuracy.

The EM7180 inertial sensor hub outputs orientation data in the form of quaternions using a North, East, Down (NED) convention. This is done to avoid the singularities inherent in using Euler angles (heading, pitch, and roll), and because the fusion algorithms are easier to implement with quaternions. The user would then typically convert the quaternions into a rotation matrix or Euler angles on the host microcontroller as the application might require. The user may also choose to output Euler angles directly from the SENtral, where the conversion from quaternions is done internally. In either case, the SENtral needs to be properly configured to produce the correct absolute orientation. This is done through the specification of calibration matrices written to the configuration file and stored on the board-mounted EEPROM for uploading to the SENtral on power up or transferred to the SENtral directly from the host.

Calibration matrix is a bit of a misnomer since the information contained in the matrices has little to do with correcting bias error or scaling the sensor data; this is done elsewhere. Rather, the calibration matrices for each of the three required sensors (accelerometer, gyroscope, and magnetometer) tell the SENtral the relative orientation of the individual sensor axes with respect to each other to allow the fusion of the sensor data into quaternions that represent the absolute orientation of the integrated device. Because different applications can use a variety of sensors in multiple relative orientations to one another, there must be a general method to construct the calibration matrices for each particular SENtral + accel + gyro + mag system. This will be illustrated here using the Ultimate Sensor Fusion Solution board shown here:

![USFS](https://d3s5r33r268y59.cloudfront.net/44691/products/thumbs/2015-12-03T04:55:57.097Z-EM7180MP9250%20006.jpg.2560x2560_q85.jpg)

This design uses the MPU9250 9 degree-of-freedom (9 DoF) inertial motion sensor made by Invensense. The MPU9250 is a combination 3-axis accelerometer, 3-axis gyro, and 3-axis magnetometer embedded in a single 3 mm x 3 mm QFN-24 package. On this board it is mounted directly in the center to avoid false acceleration reading due to simple rotations. The sensing orientation for each MPU9250 sensor is given in the [datasheet](http://store.invensense.com/datasheets/invensense/MPU9250REV1.0.pdf) and provides the basis for constructing the SENtral calibration matrices. Here it is:

![MPU9250 axes orientation](https://cloud.githubusercontent.com/assets/6698410/12069132/62e57ed6-afd5-11e5-9baf-d005126a711a.jpg)

Note the pin 1 indicator in the datasheet figure which relates the sensing axes to the package reference frame.  Notice that the x and y sensing axes for the accel and gyro sensors are oriented in the same direction but the orientation is reversed for the embedded AK8963C magnetometer. The MPU9250 is mounted on the board with pin one at top left (unfortunately it can't be seen in the image above), this means the top of the board, which we choose to designate as North, is in the direction of the +y accel/gyro axes and the +x magnetometer axis. The magnetometer z-axis response is opposite to that of the accelerometer and gyroscope. You can appreciate now why we need some method to keep track of the sensor orientations; they are often quite different from each other!

The method shown below to construct the calibration matrices works for any arbitrary sensor axes orientation. The SENtral calibration matrices will depend also on the particular orientation the package is mounted on the application device. And lastly, the calibration matrices depend on which direction the user chooses to refer to North. Once these three elements are known or decided, the user can construct the calibration matrices.

The first step is to choose a direction for North. In this example, North will be assigned to point along the +y-direction of the accelerometer, in this case toward the top of the board. This choice is arbitrary and the accel x-axis could just as easily be chosen. Knowing the desired direction of North, the relative sensor axes orientation, and the orientation of the device package on the pcb, we can construct the SENtral calibration matrices. Let us start with the gyro.

The general prescription to calculate the sensor calibration matrices is to solve the matrix equation for each sensor

![general matrix](https://cloud.githubusercontent.com/assets/6698410/12069214/0566f024-afd9-11e5-8f60-261a7fe45afa.jpg)

where the 3 x 3 calibration matrix allows the sensor responses on the sensor x-, y-, and z-axes to be transformed into responses along the North, East, and Down directions of the SENtral. We have chosen the top of the board to be the North direction. So for the gyro, the sensor y-axis points along the North direction, the sensor x-axis point along the East direction, and the sensor z-axis points along the –Down (Up) direction. Thus we have the result:

N = Gy, E = Gx, D = -Gz 

or in matrix form, the gyro calibration matrix that converts x, y, z sensor data into N, E, D data is by the usual rules of matrix math simply:

![gyro cal matrix](https://cloud.githubusercontent.com/assets/6698410/12069260/a33101cc-afda-11e5-8b68-a63c9c981cac.jpg)

This is the calibration matrix requested for the gyro (and accel and mag, in their turn) when using the SENtral toolkit to construct the configuration file that tells the SENtral which sensors to expect, how to address them, which interrupts belong to which sensor, and in what relative orientation the sensor axes will be.

The same procedure is followed to obtain the accelerometer calibration matrix, and since the sensing axes of the gyro and accel have the same relative orientation, one might expect their calibration matrices to be the same. However, they are not. This is because of the convention concerning gravity. Even though gravity acts downward, by convention an accelerometer will read +1 g along the z-axis when the z-axis is pointing up. In other words, we need to invert the calibration matrix such that the entries are (almost) always the inverse (multiplied by -1) of the gyro calibration matrix:

![accel calibration matrix](https://cloud.githubusercontent.com/assets/6698410/12069264/adc23732-afda-11e5-88c8-7fc5b1aa4f15.jpg)

Lastly, it is clear that the magnetometer +x-axis is pointing in the defined North direction, the y axis in the East direction, and the +z-axis is pointing down. Therefore, the corresponding calibration matrix for the magnetometer is:

![mag calibration file](https://cloud.githubusercontent.com/assets/6698410/12069266/b3802440-afda-11e5-84a4-8beb0720f045.jpg)

This simple procedure to calculate the calibration matrices must be performed for every new design where the orientation of a previously used sensor on the pcb has been changed, where the choice of which direction will be defined as North has been changed, and/or where a new sensor with different relative sensor axes orientation has been chosen for an application.

The last topic we will cover here is the procedure for writing a configuration file to the EEPROM. There might be a variety of ways to do this but the two-step process I have found works for most controllers is to use an SD card reader like [this one](https://www.adafruit.com/products/254). First step, drag and drop the configuration file (xxx.fw) onto the SD card using a laptop or pc. Second step, connect the SD card reader to the microcontroller (using the SPI port) and use [this program](https://github.com/kriswiner/EM7180_SENtral_sensor_hub/blob/master/FirmwareUpload.ino) to read the configuration file from the SD card and send the file byte-by-byte to the EEPROM using the I2C bus. This method is a bit clunky since I would prefer to write the file directly from the pc to the EEPROM. However, I have found no good way to do this, and the clunky method is straightforward and robust. 

The advantage of the SENtral over other solutions (besides superior accuracy) is its flexibility and configurability. The price is a little more work to configure it for the specific choices made in the end application. The good news is most users will never have to bother with creating and loading a new configuration file to the SENtral. The EM7180 sensor fusion solutions come with the appropriate configuration file already loaded so the user just has to plug and play.