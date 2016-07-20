The SENtral requires a host and the host requires a program to tell it how to initialize, configure and read from the SENtral. The host side program required to get the full function from the Ultimate Sensor Fusion Solution is reposited [here](https://github.com/kriswiner/EM7180_SENtral_sensor_hub/blob/master/EM7180_MPU9250%2BBMP280.ino). It is extremely well commented and most of it is self explanatory but we will look at specific portions with a fuller explanation next.

**SENtral Initialization**

The majority of the code lines are taken up with register specification and SENtral initialization. It is worth going through the latter in some detail.

The construction of the host-side code allows the SENtral to be operated in either the pass-through or master modes. Master mode is when the SENtral manages all of the sensors and either raw, scaled or fused sensor data can be read by the host from the SENtral registers via I2C. Pass-through mode literally allows the host to pass through (or by) the SENtral and communicate directly with the sensors to get raw and scaled sensor data. In the pass through mode, there is no SENtral fusion performed but open-source sensor fusion using the Madgwick or Mahony algorithms can be performed. In this mode, it is like the SENtral was not on the board. The choice of mode is made by the user in choosing either passThru = TRUE or passThru = FALSE. The other basic choice is SerialDebug = TRUE or FALSE to get lots of debug data spewed to the Serial monitor or none. Most of the code (or sketch in Arduino-speak) is identical to that required to read the [MPU9250](https://www.tindie.com/products/onehorse/mpu9250-teensy-31-add-on-shields/) motion and BMP280 or MS5637 pressure sensors. Let's take a closer look at the SENtral-specific additions.

      // Read SENtral device information
      uint16_t ROM1 = readByte(EM7180_ADDRESS, EM7180_ROMVersion1);
      uint16_t ROM2 = readByte(EM7180_ADDRESS, EM7180_ROMVersion2);
      Serial.print("EM7180 ROM Version: 0x"); Serial.print(ROM1, HEX); Serial.println(ROM2, HEX); Serial.println("Should be: 0xE609");
      uint16_t RAM1 = readByte(EM7180_ADDRESS, EM7180_RAMVersion1);
      uint16_t RAM2 = readByte(EM7180_ADDRESS, EM7180_RAMVersion2);
      Serial.print("EM7180 RAM Version: 0x"); Serial.print(RAM1); Serial.println(RAM2);
      uint8_t PID = readByte(EM7180_ADDRESS, EM7180_ProductID);
      Serial.print("EM7180 ProductID: 0x"); Serial.print(PID, HEX); Serial.println(" Should be: 0x80");
      uint8_t RID = readByte(EM7180_ADDRESS, EM7180_RevisionID);
      Serial.print("EM7180 RevisionID: 0x"); Serial.print(RID, HEX); Serial.println(" Should be: 0x02");


This bit of code is simply reading the SENtral device information we showed in the last section on the configuration file. The ROM version, RAM version, Product and Revision IDs of the SENtral device are read from the SENtral and displayed on the serial monitor. This is an excellent test to see if the host communication with SENtral is working correctly.

The next bit of code checks which sensors are connected to the SENtral.

    // Check which sensors can be detected by the EM7180
    uint8_t featureflag = readByte(EM7180_ADDRESS, EM7180_FeatureFlags);
    if(featureflag & 0x01)  Serial.println("A barometer is installed");
    if(featureflag & 0x02)  Serial.println("A humidity sensor is installed");
    if(featureflag & 0x04)  Serial.println("A temperature sensor is installed");
    if(featureflag & 0x08)  Serial.println("A custom sensor is installed");
    if(featureflag & 0x10)  Serial.println("A second custom sensor is installed");
    if(featureflag & 0x20)  Serial.println("A third custom sensor is installed");

The SENtral requires an accelerometer. gyro, and magnetometer to function properly. And it may also have a barometer, thermometer, humidity sensor and up to three other custom sensors such as proximity and ambient light sensors. You might ask what use is a humidity or proximity sensor for absolute orientation. Well, the SENtral is a general processor with enough spare capacity to both manage other sensors while still providing its core absolute orientation functions and also provide new syntheses of the data. For example, we have combined the accelerometer data with the pressure data to provide drift-stabilized altitude estimation. Maybe there are other data syntheses that could be equally useful. Wouldn't it be wonderful if proximity and ambient light sensors ([VL6180X](http://www.st.com/web/catalog/mmc/FM132/CL2136/SC1934/PF260441), for example) could provide fused data to detect complicated gesture recognition in a very small package? We are working on it!

Next, EEPROM detection and the reading of the configuration file are managed:

    // Check SENtral status, make sure EEPROM upload of firmware was accomplished
    byte STAT = (readByte(EM7180_ADDRESS, EM7180_SentralStatus) & 0x01);
    if(readByte(EM7180_ADDRESS, EM7180_SentralStatus) & 0x01)  Serial.println("EEPROM detected on the sensor bus!");
    if(readByte(EM7180_ADDRESS, EM7180_SentralStatus) & 0x02)  Serial.println("EEPROM uploaded config file!");
    if(readByte(EM7180_ADDRESS, EM7180_SentralStatus) & 0x04)  Serial.println("EEPROM CRC incorrect!");
    if(readByte(EM7180_ADDRESS, EM7180_SentralStatus) & 0x08)  Serial.println("EM7180 in initialized state!");
    if(readByte(EM7180_ADDRESS, EM7180_SentralStatus) & 0x10)  Serial.println("No EEPROM detected!");
    int count = 0;
    while(!STAT) {
    writeByte(EM7180_ADDRESS, EM7180_ResetRequest, 0x01);
    delay(500);  
    count++;  
    STAT = (readByte(EM7180_ADDRESS, EM7180_SentralStatus) & 0x01);
    if(readByte(EM7180_ADDRESS, EM7180_SentralStatus) & 0x01)  Serial.println("EEPROM detected on the sensor bus!");
    if(readByte(EM7180_ADDRESS, EM7180_SentralStatus) & 0x02)  Serial.println("EEPROM uploaded config file!");
    if(readByte(EM7180_ADDRESS, EM7180_SentralStatus) & 0x04)  Serial.println("EEPROM CRC incorrect!");
    if(readByte(EM7180_ADDRESS, EM7180_SentralStatus) & 0x08)  Serial.println("EM7180 in initialized state!");
    if(readByte(EM7180_ADDRESS, EM7180_SentralStatus) & 0x10)  Serial.println("No EEPROM detected!");
    if(count > 10) break;
    }
  
    if(!(readByte(EM7180_ADDRESS, EM7180_SentralStatus) & 0x04))  Serial.println("EEPROM upload successful!");
    delay(1000); // give some time to read the screen

After all of the sensors have been detected, the SENtral status register is read in a loop until the EEPROM has been detected. Then the configuration file is read, the checksum is calculated which confirms the successful configuration upload. At this point, the SENtral is ready to process data. Notice that there is provision for error detection and reporting in case the EEPROM is not detected, or the checksum is incorrect, etc. This is a general feature of this host-side program, that it provides maximal information when available.

The next portion of the code initializes the SENtral, configures the individual sensors, sets up the host interrupt, and places the SENtral in normal run (master) mode.

    // Set up the SENtral as sensor hub in normal operating mode
    if(!passThru) {
    // Enter EM7180 initialized state
    writeByte(EM7180_ADDRESS, EM7180_HostControl, 0x00); // set SENtral in initialized state to configure registers
    writeByte(EM7180_ADDRESS, EM7180_PassThruControl, 0x00); // make sure pass through mode is off
    writeByte(EM7180_ADDRESS, EM7180_HostControl, 0x01); // Force initialize
    writeByte(EM7180_ADDRESS, EM7180_HostControl, 0x00); // set SENtral in initialized state to configure registers
    
    //Setup LPF bandwidth (BEFORE setting ODR's)
    writeByte(EM7180_ADDRESS, EM7180_ACC_LPF_BW, 0x03); // 41Hz
    writeByte(EM7180_ADDRESS, EM7180_GYRO_LPF_BW, 0x03); // 41Hz
    // Set accel/gyro/mag desired ODR rates
    writeByte(EM7180_ADDRESS, EM7180_QRateDivisor, 0x01); // 100 Hz
    writeByte(EM7180_ADDRESS, EM7180_MagRate, 0x64); // 100 Hz
    writeByte(EM7180_ADDRESS, EM7180_AccelRate, 0x14); // 200/10 Hz
    writeByte(EM7180_ADDRESS, EM7180_GyroRate, 0x14); // 200/10 Hz
    writeByte(EM7180_ADDRESS, EM7180_BaroRate, 0x80 | 0x32);  // set enable bit and set Baro rate to 25 Hz
    // writeByte(EM7180_ADDRESS, EM7180_TempRate, 0x19);  // set enable bit and set rate to 25 Hz

    // Configure operating mode
    writeByte(EM7180_ADDRESS, EM7180_AlgorithmControl, 0x00); // read scaled sensor data
    // Enable interrupt to host upon certain events
    // choose host interrupts when any sensor updated (0x40), new gyro data (0x20), new accel data (0x10),
    // new mag data (0x08), quaternions updated (0x04), an error occurs (0x02), or the SENtral needs to be reset(0x01)
    writeByte(EM7180_ADDRESS, EM7180_EnableEvents, 0x07);
    // Enable EM7180 run mode
    writeByte(EM7180_ADDRESS, EM7180_HostControl, 0x01); // set SENtral in normal run mode


This is where it gets a little complicated. First of all, we can set the low-pass filter rates of the accel and gyro. The byte corresponds to the variable DLPF_CFG described in the MPU9250 [register map](http://43zrtwysvxb2gf29r5o0athu.wpengine.netdna-cdn.com/wp-content/uploads/2015/02/MPU-9250-Register-Map.pdf) on pages 13 and 15. The bandwidths of the gyro and accel can be varied independently from 5 Hz to 250 (gyro) or 460 (accel) Hz. Both the accel and gyro sample rates are entered as the desired rate divided by ten expressed as hexadecimal. So the desired accel (and gyro) rates in this case are 200 Hz, divided by 10 is 20 and expressed in hexadecimal is 0x14. The magnetometer sample rate is entered directly as hexadecimal so here we are asking for mag data at 100 Hz = 0x64. The quaternion update rate can be as high as the gyro rate or can be chosen to be an integer divisor of the gyro rate. So in this case we have set the gyro rate at 200 Hz and the quaternion divisor is 2 so the quaternion update rate is 100 Hz. 

Lastly we can set the barometer update rate to 25 Hz but since both the MS5637 and BMP280 barometers have to perform a conversion to read raw temperature and then another conversion to read raw pressure, and because both raw temperature and pressure reads are required to produce on absolute pressure measurement, we enter 0x32 = 50 Hz to obtain absolute pressure readings at the desired 25 Hz rate. The extra bit 0x80 is a flag telling the SENtral that we want sensor data from sensors in addition to the accel/gyro, and mag. Whew!

The AlgorithmControl register allows the choice of whether scaled or raw sensor data are to be read from the SENtral in addition to quaternions or Euler angles. The host interrupt is configured to alert the host to a series of specific events. Finally the SENtral is placed in the normal (or master) run mode.

The next section of code is optional but illustrates a very useful functionality of the EM7180. It is called parameter transfer and it is described in some detail in the EM7180 datasheet. The idea is that there is a set of registers reserved for writing from and reading to the host that reside on the SENtral and provide a means for the host to read data normally available only internally to the SENtral and a means for the host to write data to the SENtral beyond that provisioned for by dedicated registers. The way to think about this parameter transfer space is as a set of private registers that can be used to additionally configure the SENtral beyond those nominally available as public, dedicated registers in the register map. Going through the setting of the full-scale ranges will illustrate how we can make use of the parameter transfer.

    // EM7180 parameter adjustments
    Serial.println("Beginning Parameter Adjustments");
  
    // Read sensor default FS values from parameter space
    writeByte(EM7180_ADDRESS, EM7180_ParamRequest, 0x4A); // Request to read parameter 74
    writeByte(EM7180_ADDRESS, EM7180_AlgorithmControl, 0x80); // Request parameter transfer process
    byte param_xfer = readByte(EM7180_ADDRESS, EM7180_ParamAcknowledge);
    while(!(param_xfer==0x4A)) {
    param_xfer = readByte(EM7180_ADDRESS, EM7180_ParamAcknowledge);
    }
    param[0] = readByte(EM7180_ADDRESS, EM7180_SavedParamByte0);
    param[1] = readByte(EM7180_ADDRESS, EM7180_SavedParamByte1);
    param[2] = readByte(EM7180_ADDRESS, EM7180_SavedParamByte2);
    param[3] = readByte(EM7180_ADDRESS, EM7180_SavedParamByte3);
    EM7180_mag_fs = ((int16_t)(param[1]<<8) | param[0]);
    EM7180_acc_fs = ((int16_t)(param[3]<<8) | param[2]);
    Serial.print("Magnetometer Default Full Scale Range: +/-"); Serial.print(EM7180_mag_fs); Serial.println("uT");
    Serial.print("Accelerometer Default Full Scale Range: +/-"); Serial.print(EM7180_acc_fs); Serial.println("g");
    writeByte(EM7180_ADDRESS, EM7180_ParamRequest, 0x4B); // Request to read  parameter 75
    param_xfer = readByte(EM7180_ADDRESS, EM7180_ParamAcknowledge);
    while(!(param_xfer==0x4B)) {
    param_xfer = readByte(EM7180_ADDRESS, EM7180_ParamAcknowledge);
    }
    param[0] = readByte(EM7180_ADDRESS, EM7180_SavedParamByte0);
    param[1] = readByte(EM7180_ADDRESS, EM7180_SavedParamByte1);
    param[2] = readByte(EM7180_ADDRESS, EM7180_SavedParamByte2);
    param[3] = readByte(EM7180_ADDRESS, EM7180_SavedParamByte3);
    EM7180_gyro_fs = ((int16_t)(param[1]<<8) | param[0]);
    Serial.print("Gyroscope Default Full Scale Range: +/-"); Serial.print(EM7180_gyro_fs); Serial.println("dps");
    writeByte(EM7180_ADDRESS, EM7180_ParamRequest, 0x00); //End parameter transfer
    writeByte(EM7180_ADDRESS, EM7180_AlgorithmControl, 0x00); // re-enable algorithm
  
    //Disable stillness mode
    EM7180_set_integer_param (0x49, 0x00);
  
    //Write desired sensor full scale ranges to the EM7180
    EM7180_set_mag_acc_FS (0x3E8, 0x08); // 1000 uT, 8 g
    EM7180_set_gyro_FS (0x7D0); // 2000 dps
  
    // Read sensor new FS values from parameter space
    writeByte(EM7180_ADDRESS, EM7180_ParamRequest, 0x4A); // Request to read  parameter 74
    writeByte(EM7180_ADDRESS, EM7180_AlgorithmControl, 0x80); // Request parameter transfer process
    param_xfer = readByte(EM7180_ADDRESS, EM7180_ParamAcknowledge);
    while(!(param_xfer==0x4A)) {
    param_xfer = readByte(EM7180_ADDRESS, EM7180_ParamAcknowledge);
    }
    param[0] = readByte(EM7180_ADDRESS, EM7180_SavedParamByte0);
    param[1] = readByte(EM7180_ADDRESS, EM7180_SavedParamByte1);
    param[2] = readByte(EM7180_ADDRESS, EM7180_SavedParamByte2);
    param[3] = readByte(EM7180_ADDRESS, EM7180_SavedParamByte3);
    EM7180_mag_fs = ((int16_t)(param[1]<<8) | param[0]);
    EM7180_acc_fs = ((int16_t)(param[3]<<8) | param[2]);
    Serial.print("Magnetometer New Full Scale Range: +/-"); Serial.print(EM7180_mag_fs); Serial.println("uT");
    Serial.print("Accelerometer New Full Scale Range: +/-"); Serial.print(EM7180_acc_fs); Serial.println("g");
    writeByte(EM7180_ADDRESS, EM7180_ParamRequest, 0x4B); // Request to read  parameter 75
    param_xfer = readByte(EM7180_ADDRESS, EM7180_ParamAcknowledge);
    while(!(param_xfer==0x4B)) {
    param_xfer = readByte(EM7180_ADDRESS, EM7180_ParamAcknowledge);
    }
    param[0] = readByte(EM7180_ADDRESS, EM7180_SavedParamByte0);
    param[1] = readByte(EM7180_ADDRESS, EM7180_SavedParamByte1);
    param[2] = readByte(EM7180_ADDRESS, EM7180_SavedParamByte2);
    param[3] = readByte(EM7180_ADDRESS, EM7180_SavedParamByte3);
    EM7180_gyro_fs = ((int16_t)(param[1]<<8) | param[0]);
    Serial.print("Gyroscope New Full Scale Range: +/-"); Serial.print(EM7180_gyro_fs); Serial.println("dps");
    writeByte(EM7180_ADDRESS, EM7180_ParamRequest, 0x00); //End parameter transfer
    writeByte(EM7180_ADDRESS, EM7180_AlgorithmControl, 0x00); // re-enable algorithm


First, you have to know that the full-scale range data for the accel/gyro/mag can be found in registers available for user reading via the parameter transfer process (see page 35 of the data sheet). These are parameters 74 and 75, each made up of two 2-byte registers worth of data. That's just how the private parameters are designed.
The section starts by sending a parameter request to read parameter 74, algorithm control is placed in parameter transfer mode, and the parameter transfer variable is tested until confirmation that parameter 74 transfer has been complete. At this point there are four bytes corresponding to parameter 74 available to the host. The four bytes are parsed to reconstruct the default magnetometer and accelerometer full-scale ranges, which are then printed to the serial monitor. The same procedure is used to read the four bytes corresponding to parameter 75, which contains the gyro full-scale range. 

Next the stillness mode is disabled. This is one of many variables accessible to the (sophisticated) user to configure the SENtral sensor fusion to better match the intended application. In this case, the stillness mode is turned off because it will shut down one or more sensors if lack of motion is detected to save power. This is fine if the device is being worn, or in a car, for example, but for a UAV or any flying vehicle it can be disastrous, which is why it is turned off in this example.

The last section of this code simply reverses the parameter transfer process to write desired full-scale ranges to the same parameters in effect over-riding the default full-scale range selection with those specified by the user using these functions:

    //Write desired sensor full scale ranges to the EM7180
    EM7180_set_mag_acc_FS (0x3E8, 0x08); // 1000 uT, 8 g
    EM7180_set_gyro_FS (0x7D0); // 2000 dps

Then the parameter transfer process is used to read the full-scale ranges again to confirm.

The reason this somewhat clunky parameter transfer process is necessary for the full-scale ranges, but not for the user specification of the sample data rate, is because the full-scale range was not expected to be changed by the user (think cellphone). And there are a lot of variables that can be changed by the user using this process but were expected to be good enough for the default use case. Most users (and use cases) will never need to make changes beyond the full-scale range and a few others (warm start also uses parameter transfer). But it is useful to know that for some particular use cases, the SENtral algorithms can be somewhat tailored to optimize performance.

The last section of code in what might be considered SENtral initialization simply checks the status of algorithms and sensors to detect possible anomalies.

      // Read EM7180 status
      uint8_t runStatus = readByte(EM7180_ADDRESS, EM7180_RunStatus);
      if(runStatus & 0x01) Serial.println(" EM7180 run status = normal mode");
      uint8_t algoStatus = readByte(EM7180_ADDRESS, EM7180_AlgorithmStatus);
      if(algoStatus & 0x01) Serial.println(" EM7180 standby status");
      if(algoStatus & 0x02) Serial.println(" EM7180 algorithm slow");
      if(algoStatus & 0x04) Serial.println(" EM7180 in stillness mode");
      if(algoStatus & 0x08) Serial.println(" EM7180 mag calibration completed");
      if(algoStatus & 0x10) Serial.println(" EM7180 magnetic anomaly detected");
      if(algoStatus & 0x20) Serial.println(" EM7180 unreliable sensor data");
      uint8_t passthruStatus = readByte(EM7180_ADDRESS, EM7180_PassThruStatus);
      if(passthruStatus & 0x01) Serial.print(" EM7180 in passthru mode!");
      uint8_t eventStatus = readByte(EM7180_ADDRESS, EM7180_EventStatus);
      if(eventStatus & 0x01) Serial.println(" EM7180 CPU reset");
      if(eventStatus & 0x02) Serial.println(" EM7180 Error");
      if(eventStatus & 0x04) Serial.println(" EM7180 new quaternion result");
      if(eventStatus & 0x08) Serial.println(" EM7180 new mag result");
      if(eventStatus & 0x10) Serial.println(" EM7180 new accel result");
      if(eventStatus & 0x20) Serial.println(" EM7180 new gyro result"); 
  
      delay(1000); // give some time to read the screen
  
      // Check sensor status
      uint8_t sensorStatus = readByte(EM7180_ADDRESS, EM7180_SensorStatus);
      Serial.print(" EM7180 sensor status = "); Serial.println(sensorStatus);
      if(sensorStatus & 0x01) Serial.print("Magnetometer not acknowledging!");
      if(sensorStatus & 0x02) Serial.print("Accelerometer not acknowledging!");
      if(sensorStatus & 0x04) Serial.print("Gyro not acknowledging!");
      if(sensorStatus & 0x10) Serial.print("Magnetometer ID not recognized!");
      if(sensorStatus & 0x20) Serial.print("Accelerometer ID not recognized!");
      if(sensorStatus & 0x40) Serial.print("Gyro ID not recognized!");
  
      Serial.print("Actual MagRate = "); Serial.print(readByte(EM7180_ADDRESS, EM7180_ActualMagRate)); Serial.println(" Hz"); 
      Serial.print("Actual AccelRate = "); Serial.print(10*readByte(EM7180_ADDRESS, EM7180_ActualAccelRate)); Serial.println(" Hz"); 
      Serial.print("Actual GyroRate = "); Serial.print(10*readByte(EM7180_ADDRESS, EM7180_ActualGyroRate)); Serial.println(" Hz"); 
      Serial.print("Actual BaroRate = "); Serial.print(readByte(EM7180_ADDRESS, EM7180_ActualBaroRate)); Serial.println(" Hz"); 
      //  Serial.print("Actual TempRate = "); Serial.print(readByte(EM7180_ADDRESS, EM7180_ActualTempRate)); Serial.println(" Hz"); 

This check of algorithm status should return the run status (normal mode) and whether there has been detected some anomalous condition (magnetic anomaly, unreliable sensor data, etc). The event status register should show that new sensor data and quaternion results are available. This is a good sign the SENtral is functioning normally after the configuration and initialization just concluded. The sensor status register will detect if one or more sensors is not acknowledging or there is an I2C address error. Finally, the actual sensor data rates used by the SENtral are read and output. This might seem superfluous since the user has already specified the desired rates. Yes, but the desired rate might not always be available and the SENtral will choose the next lower rate if an unavailable rate is desired. So this check simply confirms the actual rate the SENtral will use to sample sensor data.

**Retrieval of Data from the SENtral**

After all this initialization the actual data reading might seem anti-climactic. The data read functions are very similar to those used in the pass-through mode except that the functions involve reading SENtral registers instead of those from the individual sensors as in the usual case. Here is the data read section for the master mode:

     if(!passThru) {
    
     // Check event status register, way to check data ready by polling rather than interrupt
     uint8_t eventStatus = readByte(EM7180_ADDRESS, EM7180_EventStatus); // reading clears the register
  
     // Check for errors
     if(eventStatus & 0x02) { // error detected, what is it?
  
     uint8_t errorStatus = readByte(EM7180_ADDRESS, EM7180_ErrorRegister);
     if(!errorStatus) {
     Serial.print(" EM7180 sensor status = "); Serial.println(errorStatus);
     if(errorStatus == 0x11) Serial.print("Magnetometer failure!");
     if(errorStatus == 0x12) Serial.print("Accelerometer failure!");
     if(errorStatus == 0x14) Serial.print("Gyro failure!");
     if(errorStatus == 0x21) Serial.print("Magnetometer initialization failure!");
     if(errorStatus == 0x22) Serial.print("Accelerometer initialization failure!");
     if(errorStatus == 0x24) Serial.print("Gyro initialization failure!");
     if(errorStatus == 0x30) Serial.print("Math error!");
     if(errorStatus == 0x80) Serial.print("Invalid sample rate!");
     }
  
     // Handle errors ToDo
     }
 
     // if no errors, see if new data is ready
     if(eventStatus & 0x10) { // new acceleration data available
     readSENtralAccelData(accelCount);
  
    // Now we'll calculate the acceleration value into actual g's
    ax = (float)accelCount[0]*0.000488;  // get actual g value
    ay = (float)accelCount[1]*0.000488;    
    az = (float)accelCount[2]*0.000488;  
    }
  
    if(readByte(EM7180_ADDRESS, EM7180_EventStatus) & 0x20) { // new gyro data available
    readSENtralGyroData(gyroCount);
  
    // Now we'll calculate the gyro value into actual dps's
    gx = (float)gyroCount[0]*0.153;  // get actual dps value
    gy = (float)gyroCount[1]*0.153;    
    gz = (float)gyroCount[2]*0.153;  
    }

    if(readByte(EM7180_ADDRESS, EM7180_EventStatus) & 0x08) { // new mag data available
    readSENtralMagData(magCount);
  
    // Now we'll calculate the mag value into actual G's
    mx = (float)magCount[0]*0.305176;  // get actual G value
    my = (float)magCount[1]*0.305176;    
    mz = (float)magCount[2]*0.305176;  
    }
   
    //   if(readByte(EM7180_ADDRESS, EM7180_EventStatus) & 0x04) { // new quaternion data available
    readSENtralQuatData(Quat); 
    //   }

    // get MS5637 pressure
    if(readByte(EM7180_ADDRESS, EM7180_EventStatus) & 0x40) { // new baro data available
    //   Serial.println("new Baro data!");
    rawPressure = readSENtralBaroData();
    pressure = (float)rawPressure*0.01f +1013.25f; // pressure in mBar

    // get MS5637 temperature
    rawTemperature = readSENtralTempData();  
    temperature = (float) rawTemperature*0.01;  // temperature in degrees C
    }
   
    }

The first check is the event status register, which allows error detection if bit 1 is set, and shows which sensor has data ready. Assuming no error is detected, the event status is checked to determine which type of data is ready to be read. If one or more data types is ready to be read, the raw counts are returned and have to be scaled in order to provide the correct scaled outputs. The scale factors are: 16 g/32768 = 0.000488 g/count for the accelerometer data, 5000 dps/32768 = 0.153 dps/count for the gyro, and 1000 microTesla/32768 = 0.305 Gauss/count for the magnetometer. Check the datasheet page 27 (or the table below) which shows how the 16 data bits are scaled by the SENtral. Note that no matter what full-scale range the user specifies, the output data will always use this same scaling when in the master mode. This is not true of the pass-through mode, where the scaling is a function of the user's choice of full-scale range.

After the scaled data is read, the quaternions (or Euler angles if so chosen) are read. We will discuss how the four bytes per quaternion are converted to a floating point number between 0 and 1 below. The quaternions can be used to construct the Euler angles and it is convenient to output quaternions from the SENtral to compare directly with the quaternions that result from performing Madgwick or Mahony open-source sensor fusion on the SENtral-provided scaled sensor data.

The last item of data is the pressure sensor, which is pressure in mBar (really the pressure offset from the 1013.25 mBar standard 1 Atmosphere) and the temperature in degrees Centigrade.



**Construction of a Floating Point Quaternion from the EM718X Quaternion Register Data**


From the data sheet, the quaternion data produced by the SENtral sensor fusion engine can be read by the host according to the following table:

 ![table](https://cloud.githubusercontent.com/assets/6698410/12013960/0c673a96-acd7-11e5-8aa6-41519fde7df9.gif)

Where the four quaternions that represent a unique orientation is 3D space are to be constructed from four bytes each. How is this to be accomplished?

If one simply constructs a 32 bit integer from the four bytes and recasts the result into a floating point type, the result will not be correct. The correct approach is to use a union function. First, let us take a look at one way to read the quaternions from the SENtral via the following function:

      void readSENtralQuatData(float * destination)     
      {     
      uint8_t rawData[16];  // x/y/z quaternion register data stored here    
      // Read the sixteen raw data registers into data array   
      readBytes(EM7180_ADDRESS, EM7180_QX, 16, &rawData[0]); 
      destination[1] = uint32_reg_to_float (&rawData[0]);  // Qx    
      destination[2] = uint32_reg_to_float (&rawData[4]);  // Qy   
      destination[3] = uint32_reg_to_float (&rawData[8]);  // Qz    
      destination[0] = uint32_reg_to_float (&rawData[12]); // Qw     
      }    

The function reads sixteen bytes starting with the address 0x00, defined in the host-side program to be EM7180_QX, the first of sixteen registers containing the quaternion data. These sixteen bytes contain all the information necessary to construct the four floating point quaternions. The four bytes corresponding to each of four quaternions (16 bytes total) are passed to a stitching function that takes four individual bytes for each quaternion element, constructs a 32-bit unsigned integer, and then properly converts the integer to a floating point number between 0 and 1. Here is that function:

     static inline float uint32_reg_to_float (uint8_t *buf)   
     {    
       union {    
       uint32_t ui32;    
       float f;    
       } u;     

       u.ui32 =     (((uint32_t)buf[0]) +    
               (((uint32_t)buf[1]) <<  8) +    
               (((uint32_t)buf[2]) << 16) +     
               (((uint32_t)buf[3]) << 24));     
       return u.f;     
     }      

The function gets passed a pointer to the four bytes making up one component of the quaternion (Qx, for example). The function employs a union to store the uint32_t word constructed from the four bytes and then returns the memory location of the word as a floating point number. This floating point number is then stored in one of four destination arrays, each representing the quaternion element in the proper floating point format. The end result is that the four floating point elements of the destination array in the readSENtralQuatData function return the correct floating point values of the quaternion data to the host program. 

 
**Heading, Pitch, and Roll**

In order to convert quaternion data into absolute orientation data reported as Euler angles (also known as heading, pitch, and roll), the following relations can be used:
 
Heading = atan2[(Qx2 – Qy2 – Qz2 + Qw2), 2*(QxQy + QzQw)]    
Pitch = asin[-2*(QxQz – QyQw)]      
Roll = atan2[(–Qx2 – Qy2 + Qz2 + Qw2), 2*(QxQw + QyQz)] ,       

where the quaternions Qx, Qy, Qz, Qw are the outputs from the SENtral in the NED convention and the results are in radians. In order to convert to degrees multiply the result by 180/pi. (pi = 3.14159…).  

The atan2 function produces values between –pi and +pi. In order to have the heading behave like a compass and report from 0 to 360 degrees, translate by (add) 2pi whenever the heading result is negative (<0) before converting to degrees. 

Verify that the SENtral is configured properly by confirming that the heading varies between 0° – 360°. (_i.e._ it matches what you would expect on a compass) and increases in the clockwise direction. Also that the pitch increases when pitching upward and the range is ±180°, and that the roll increases when rolling clockwise and the range is ±90°. 

Lastly, since magnetic North and True North can deviate depending on the magnetic declination, some consideration of this effect can produce a more accurate absolute orientation. For example, the magnetic declination was 13 degrees 40 minutes East in San Francisco on 9/18/2015, meaning one has to add 13.7 degrees to the heading to get True North. It is better to do this before the addition of 2pi in the above translation test to avoid large discontinuities in heading.

**Gravity and Linear Acceleration**

One of the advantages of using the quaternion rather than Euler angle output from the EM7180 is that there are several interesting quantities in addition to yaw, pitch, and roll that can be constructed from quaternions on the host. Of principle interest for navigation are the estimation of gravity and linear acceleration (acceleration with the gravity components removed). 

The heading or yaw provides orientation relative to a fixed axis along True North and parallel to the ground. For any kind of rolling or flying robot, an estimation of the gravity vector provides a convenient (and really the only) reference for the fixed axis perpendicular to the ground. 

Likewise, estimation of acceleration with the gravity components removed provides the inertial information from which estimations of instantaneous velocity, through single integration, and relative position, through double integration, can be made. These estimates are limited in accuracy by the jitter or white noise of the underlying sensors, which when integrated produces an additive, compounding error rendering inaccurate estimates of position in a fairly short time even for well calibrated and stable sensors. Still, velocity estimation and dead reckoning are possible in many applications and gravity-free acceleration is one of the ingredients that make this possible.

Practically, we begin by constructing elements of the 3 x 3 rotation matrix from the quaternion values. We don't really need all of them, just the following:

        a12 =   2.0f * (q[1] * q[2] + q[0] * q[3]);
        a22 =   q[0] * q[0] + q[1] * q[1] - q[2] * q[2] - q[3] * q[3];
        a31 =   2.0f * (q[0] * q[1] + q[2] * q[3]);
        a32 =   2.0f * (q[1] * q[3] - q[0] * q[2]);
        a33 =   q[0] * q[0] - q[1] * q[1] - q[2] * q[2] + q[3] * q[3];

the yaw, pitch and roll can be constructed from these direction cosine elements of the matrix in the usual way:

        pitch = -asin(a32);
        roll  =  atan(a31, a33);
        yaw   =  atan(a12, a22);

Then the gravity estimation is simply the bottom row of the rotation matrix, namely:

        gx = -a31;
        gy = -a32;
        gz =  a33;

and the linear acceleration with gravity removed is then simply:

        linax = ax + a31;
        linay = ay + a32;
        linaz = az - a33;

where ax, ay, and az are the properly scale, measured accelerations read from the EM7180. 

With the absolute orientation estimation and the dynamical linear acceleration it should be possible to estimate instantaneous velocities and even track position changes for short times. In more sophisticated approaches, the linear acceleration and the resulting velocity estimates are coupled with step counting and augmented with GPS velocity and position estimates for dead reckoning and pedometry applications.

