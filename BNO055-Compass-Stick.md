The BNO055 has 3 sources of raw data: Accelerometer, Magnetometer, and Gyroscope that can be used with a local fusion algorithm to create a Pose or recorded individually. 

Changing between fusion and non fusion modes is achieved by writing specific bit string constants to the stick. Given that the BNO055 chip's protocol is run through its USB housing, the documented strings do not apply. Instead, use the following strings recorded via Serial Port Monitor for some of the desired commands.  

- **Config Mode (required in between step)**

        0xaa, 0x13, 0x01, 0x16, 0x02, 0x00, 0x01, 0x00, 0x00, 0x28, 0x07, 0x00, 0x01, 0x01, 0x00, 0x00, 0x00, 0x0d 0x0a 

        0xaa, 0x13, 0x01, 0x16, 0x02, 0x00, 0x01, 0x00, 0x00, 0x28, 0x3d, 0x00, 0x01, 0x01, 0x00, 0x01, 0x10, 0x0d, 0x0a

- **To AMG** - The ethernet switch requires 5V terminating in a DC barrel jack that is provided by the UPB. 
- **To NDOF** - The DC/DC converter board receives battery voltage (26V) from the UPB and converts it to 19V to be 
- **Start Stream AMG** - The ethernet switch requires 5V terminating in a DC barrel jack that is provided by the UPB. 
- **Start Stream NDOF** - The DC/DC converter board receives battery voltage (26V) from the UPB and converts it to 19V to 
 - **Stop Stream ** 

        0xaa, 0x06, 0x06, 0x00, 0x0d, 0x0a