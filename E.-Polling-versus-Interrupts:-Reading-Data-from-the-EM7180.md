
Once the EM7180 has been configured by the host (sensor full scale, bandwidth, sample rates, etc) there are two choices for acquiring data from EM7180 register reads: polling and interrupt service. 

Polling simply means reading the EventStatus register periodically or at the start of the perpetual loop, interpreting the set bits in the resulting eight-bit byte, and taking appropriate steps, i.e., read the new quaternion data or handle a reported error, etc.

Interrupt service takes advantage of the EM7180's general purpose interrupt that, when connected to a host digital pin, can be used to allow the host to query the EM7180 only when the EM7180 has some new result for it. If the user configures the EM7180 to alert the host when new data is available, the EM7180 will set the interrupt line HIGH to alert the host of a change in condition, new data.  The host can be programmed to monitor this line "in the background" and, when the line goes HIGH, the host then reads the EM7180 EventStatus register to determine which set of data is new and needs to be read.

These descriptions of polling and interrupt service sound superficially similar; in both cases the host has to read the EventStatus register and then read the corresponding data so why should one go to the trouble of setting up and using interrupts? Well, there is one important difference; the host only queries the EventStatus register if and only if the EM7180 has told the host there is new data to read. Depending on the speed of the host processor, this can result in much higher efficiency, lower overall power usage, or both. For slow processors, like an 8 MHz ATMEGA328P AVR or 16 MHz Cortex M0, there is likely to be no real improvement in performance when switching to interrupt versus polling of the EM7180. This is because whatever is happening in the perpetual loop is taking such a long time (~10 ms or more) that by the time the program reaches the top of the loop again, there is already new EM7180 data available, likely waiting there for the host to read it. However, with a MK20 ([Teensy](http://www.pjrc.com/teensy/) 3.2) 72 MHz Cortex M4 or STM32L4 ([Dragonfly](https://www.tindie.com/products/onehorse/dragonfly-stm32l4-breakout-board/)) 80 MHz Cortex M4F processor, the fast processor will poll the EventStatus register many times before new data is available. 

As an example, when using the [ESP8285](https://www.tindie.com/products/onehorse/esp8285-development-board/) with a Tensilica 80 MHz processor (no FPU) the host iterates the Madgwick open-source sensor fusion algorithm on the last set of scaled sensor data provided by the EM7180 whenever the host is not busy communicating with the EM7180 and/or reading the EM7180 data. There are other tasks the host has to perform but these are the two main ones. With polling I can achieve almost 2 kHz Madgwick iteration rates with this processor. And since, in this example, I am running the gyro and accel at 200 Hz, this means for every new set of gyro/accel data I can iterate ten times for better asymptotic orientation estimation with the Madgwick algorithm. When I switch to an interrupt-based scheme, the Madgwick algorithm runs at 3 kHz, a 50% improvement in efficiency. This means, in some sense, the ESP8285 host is spending half its time polling for data when there is no new data result. This is a terrible waste of resources and the use of interrupts instead allows the processor to attend to other tasks, sleep more often to save power, or a combination of the two which means more efficient use of available resources. The rule is simple: if you are using a slow processor, polling should be adequate; if you are using a Cortex M3 or M4 processor or faster, interrupts are the way to go.

Let's take a closer look at how to accomplish both polling and interrupt servicing in a typical host-side program.

For polling, the program will look something like this:

`

     void loop()
     {  
     if(!passThru) {

    // Check event status register, way to chech data ready by polling rather than interrupt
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
  
    // Now we'll calculate the accleration value into actual g's
    ax = (float)accelCount[0]*0.000488;  // get actual g value
    ay = (float)accelCount[1]*0.000488;    
    az = (float)accelCount[2]*0.000488;  
    }
  
    if(eventStatus & 0x20) { // new gyro data available
    readSENtralGyroData(gyroCount);
  
    // Now we'll calculate the gyro value into actual dps's
    gx = (float)gyroCount[0]*0.153;  // get actual dps value
    gy = (float)gyroCount[1]*0.153;    
    gz = (float)gyroCount[2]*0.153;  
    }

    if(eventStatus & 0x08) { // new mag data available
    readSENtralMagData(magCount);
  
    // Now we'll calculate the mag value into actual G's
    mx = (float)magCount[0]*0.305176;  // get actual G value
    my = (float)magCount[1]*0.305176;    
    mz = (float)magCount[2]*0.305176;  
    }
   
    if(eventStatus & 0x04) { // new quaternion data available
    readSENtralQuatData(Q); 
    }

    // get MS5637 pressure
    if(eventStatus & 0x40) { // new baro data available
    rawPressure = readSENtralBaroData();
    pressure = (float)rawPressure*0.01f +1013.25f; // pressure in mBar

    // get MS5637 temperature
    rawTemperature = readSENtralTempData();  
    temperature = (float) rawTemperature*0.01;  // temperature in degrees C
    }
    }
    }`


You can see the polling strategy plainly in the code snippet above, which occurs at the top of the perpetual loop. The idea is to read the EventStatus register first thing, determine which bits are set, then take the appropriate action. Simple. If the error bit is set, read the error register to determine which error(s) is set and report to the user. if the new pressure data bit is set, read the new pressure sensor data, etc. This is logically very simple and is likely the first approach most users of the EM7180 will take. But using interrupts is not all that more complicated!

Here's what you have to do. First, specify which digital IO pin on the host will be connected to the EM7180 interrupt. On the [Ultimate Sensor Fusion Solution](https://www.tindie.com/products/onehorse/ultimate-sensor-fusion-solution/), the EM7180 host interrupt is exposed on the lower right corner of the board edge and may be connected to any available host digital IO pin capable of handling interrupt service. In this example I chose host pin 14 at the tope of the program before the setup (if using Arduino):

`      int intpin = 14;  // This can be changed to any available GPIO
       bool newData = false;
       bool newMagData = false;`


I also have a couple of flags I am going to set as pat of the interrupt service routine.

Next I need to set the pin mode of the host interrupt pin, typically done in the setup portion of the program for Arduino users:

`    // Set up the interrupt pin, its set as active high, push-pull
     pinMode(intpin, INPUT);
     pinMode(myLed, OUTPUT);
     digitalWrite(myLed, HIGH);`

Finally, at the end of the setup section I need to attach an interrupt service function to the interrupt pin and specify the condition that, once detected by the host, will cause the service routine to run:

`      void setup() 
       {
       . . .

       attachInterrupt(intpin, myinthandler, RISING);  // define interrupt for INT pin output of EM7180

       // Check event status register, way to check data ready by polling rather than interrupt
       readByte(EM7180_ADDRESS, EM7180_EventStatus); // reading clears the register and interrupt
   
       }`