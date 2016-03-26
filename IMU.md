# Sparkfun 9 Degrees of Freedom - Razor IMU
https://www.sparkfun.com/products/10736

This was the first IMU that we used, it runs an arduino sketch given to us by the manufacturer. The board has a gyro, an accelerometer, and a compass.   We parsed data from this imu using serial parsing.  It has a series of calibration rutines and test applications provided by the manufacturer. 

This imu was used on the buggy until 3/26/16 when it was determined that in both the manufacturer displayed viewer and with our custom data logging software the magnetometer was too noisy while inside the buggy.   When the calibration routine was run with the imu in the buggy the manufacturer's automated scripts failed to converge. 

_** It was determined that the sparkfun imu's are susceptible to too much noise for use in the buggy**_

So we decided to move to a different  imu.

# the hillcrest freespace FSM-9 module
 http://hillcrestlabs.com/products/sensor-modules/fsm-9/