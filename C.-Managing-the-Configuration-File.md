We have mentioned that the SENtral needs to load a ~24 kbyte configuration file typically by reading it from the on-board EEPROM upon power on. But what is in the configuration file and how does it get onto the EEPROM? 

The SENtral is sensor agnostic, meaning that it can take data from almost any accelerometer, gyro, magnetometer, and barometer and provide host-readable (_i.e._, I2C register readable) heading, gravity, altitude, etc. estimations using its sensor fusion filtering algorithms. The power of having this flexibility comes at the price of having to construct and load a configuration file into the on-board EEPROM. The configuration file tells the SENtral which sensors it is to manage, what are their I2C addresses and orientations, which SENtral GPIO pins are connected to which sensor interrupts, _etc_. The EM7180-based sensor fusion solutions delivered to users already have this configuration file on the EEPROM and most users will not have to pay any attention to it; the SENtral will just work. However, for users that want to understand a little about what is going on under the hood and for any that might want to modify the configuration file, the following explanations will be of interest.

The configuration file construction and loading is discussed in detail in the EM7180 [datasheet](https://d3s5r33r268y59.cloudfront.net/datasheets/6282/2015-12-28-00-49-49/EMSentral_EM7180_Technical_Datasheet_v1_3.pdf); we will augment the information available there with some examples and extended explanations.

Firstly, let's look at the configuration file structure. From the data sheet:

![configuration file format](https://cloud.githubusercontent.com/assets/6698410/12068726/9271480e-afc8-11e5-9dfa-b0528e89cf2e.jpg)

we see that the configuration file format is a series of bytes corresponding to the information required by the SENtral to properly function. The first two bytes for all EM7180 configuration files are 0x2A and 0x65, which is simply a label signifying an EM7180 configuration file. Next comes two bytes telling the SENtral whether to execute the "programming" read from the configuration file and at what speed to run the I2C bus. Then follows a checksum to confirm the integrity of the configuration file data, and then the configuration file data proper. Here are the first few bytes of a configuration file for the Ultimate Sensor Fusion Solution coupling the EM7180 with the MPU9250 IMU and the MS5637 barometer:

![USFS config file](https://cloud.githubusercontent.com/assets/6698410/12068729/b005d5d8-afc8-11e5-9cec-f5ab46f04e5c.jpg)

You can see the first two bytes correspond to the magic bytes 0x2A and 0x65, as they should. The next byte tell the SENtral to execute the EEPROM instructions after uploading (0x00), and the fourth byte (0x12) contains the SENtral ROM version 0xE69 via bit 4 (confirmed by SENtral I2C register read) and tells the SENtral that the speed of the I2C bus is 400 kbits/s via bit 1. 

When the SENtral is powered on, it reads the configuration file from the EEPROM automatically and it is possible to confirm the ROM and RAM versions from SENtral register reads by the host:

![SENtral output after EEPROM read](https://cloud.githubusercontent.com/assets/6698410/12068912/af28d836-afcd-11e5-9fc2-e0311e59e1c6.jpg)

There is a very useful tool called the [SENtral Configuration Tool](https://www.emdeveloper.com/?page_id=105) available (registration required) at the SENtral toolkit (Library) link on the www.emdeveloper.com website. The tool doesn't yet cover all of the sensors that can be used with the SENtral (for which drivers have been written) but this should be updated soon. The tool allows the configuration file to be generated upon input of a bit of information including the I2C address of each of the accelerometer, gyro, and magnetometer devices present for the SENtral to manage, SENtral GPIO pins corresponding to the sensor interrupts as well as the "calibration" matrices. The "calibration" matrices are misnamed since the information conveyed by these matrices is the relative orientation of the sensors. This is covered in the datasheet also, but let's take a closer look, since it is crucial to get this right for the SENtral to achieve its optimal accuracy.



