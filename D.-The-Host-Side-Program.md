The SENtral requires a host and the host requires a program to tell it how to initialize, configure and read from the SENtral. We will discuss that here.

**Construction of a Floating Point Quaternion from the EM718X Quaternion Register Data**

From the data sheet, the quaternion data produced by the SENtral sensor fusion engine can be read by the host according to the following table:

 ![table](https://cloud.githubusercontent.com/assets/6698410/12013960/0c673a96-acd7-11e5-8aa6-41519fde7df9.gif)

Where the four quaternions that represent a unique orientation is 3D space are to be constructed from four bytes each. How is this to be accomplished?

If one simply constructs a 32 bit integer from the four bytes and recasts the result into a floating point type, the result will not be correct. The correct approach is to use a union function. First, let us take a look at one way to read the quaternions from the SENtral via the following function:

`void readSENtralQuatData(float * destination)`     
   `{`     
     `uint8_t rawData[16];  // x/y/z quaternion register data stored here`    
     // Read the sixteen raw data registers into data array`    
     `readBytes(EM7180_ADDRESS, EM7180_QX, 16, &rawData[0]);    
     `destination[1] = uint32_reg_to_float (&rawData[0]);  // Qx`    
     `destination[2] = uint32_reg_to_float (&rawData[4]);  // Qy`   
     `destination[3] = uint32_reg_to_float (&rawData[8]);  // Qz`    
     `destination[0] = uint32_reg_to_float (&rawData[12]); // Qw`     
   `}`    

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

Verify that the SENtral is configured properly by confirming that the heading varies between 0° – 360°. (i.e. it matches what you would expect on a compass) and increases in the clockwise direction. Also that the pitch increases when pitching upward and the range is ±180°., and that the roll increases when rolling clockwise and the range is ±90°. 

Lastly, since magnetic North and True North can deviate depending on the magnetic declination, some consideration of this effect can produce a more accurate absolute orientation. For example, the magnetic declination was 13 degrees 40 minutes East in San Francisco on 9/18/2015, meaning one has to subtract 13.7 degrees from the heading to get True North. It is better to do this before the addition of 2pi in the above translation test to avoid large discontinuities in heading.

