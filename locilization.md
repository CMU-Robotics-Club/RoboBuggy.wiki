Located on the buggy's x64 computer

Given: 


Returns: 

State: 3 values 
* Pose SE2 (x,y,rotation z)  robot frame 

System Description: Uses an manifold kf to estimate the current location of the buggy with a series of filters/sensors as input. 

## GPS
[1, 0;
 0, 1;
 0, 0]

### Observation model assume gps input is [x,y] 




## IMU
### Observation Model
[0 0 0 0 0 0;
 0 0 0 0 0 0;
 0 0 0 0 0 1];

assuming Imu input is [x_linear, y_linear, z_linear, x_rot,y_rot,z_rot]
We are only using the IMU for angular readings 

## Vision Feature Detection 
### Observation Model
[1 0 0;
 0 1 0;
 0 0 1]*detection^-1

Assuming input is world frame believed location of buggy from detection

# Motion Model (No encoders)
[1 0 0;
 0 1 0;
 0 0 1]

note our motion model is 
## Encoders
### Observation Model 
[ cos(th) cos(th)/2;
  sin(th) sin(th)/2;
        0       1]*d_encoder + [X_t-1,Y_t-1,th_t-1]' 

Where state = [X,Y,th] and encoder returns [encoder_ticks, wheel angle] 
d_encoder = encoder_t - encoder_t-1

Note this is not really a pure Observation model since we are not tracking position we will just use encoders as a position observation based on the current state.     
