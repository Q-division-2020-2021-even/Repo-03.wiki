###  Motor and battery sizing for targets

Approximate weight of one 10 cm PVC pipe = 60g 
Approximate weight of Shaft = 5g 
Approximate weight of pinion = 75g

Total weight of rotating part, M = 60 + 5 + 75 = 140g ~ 0.150kg

Coefficient of friction, n = 0.25 Coefficient of gravity, g = 9.8m^2/s

Force = n * M * g = 0.25 * 0.150 * 9.8 = 0.3675N

Radius of Disc, r = 101mm = 10.1cm Torque, T = F * r = 0.3675 * 0.1 = 0.03675Nm = 0.375kgcm Factor of safety, FOS = 1.5

Required torque = T * FOS = 0.375 * 1.5 = 5.6kgcm

Therefore , we require 200 rpm DC motor

POWER CALCULATIONS
|Components	|Quantity	|Voltage (in Volts)	|Current (in mA)|
|---------------|---------------|-----------------------|---------------|
|DC motor	    |1	         |    5                 | 	300|
|LED Bulbs	    |2	          |   5	                |        30|
|Arduino	    |1	         |    5-12              |     	100|
|PIR Sensor	   | 1	            | 5	                |      60|
|Buzzer	            |1	           |  5	                |      30|
|LCD DISPLAY         |1            |    5                |       1|
|Total	        |   ---|	     ----               |      521|

Required Total Current = 521 * 1.5 = 650mA

Therefore, We need an adapter of 12v 650 mA


###  Motor and battery sizing for the Gun

### Motorsizing for the disc

Approximate weight of one circular disc = 16g 
Approximate weight of one ping pong ball=2.7g =2.7*10 =27g

Total weight of rotating part, M = 27g+16g = 43g =0.043kg

Coefficient of friction, n = 0.25 Coefficient of gravity, g = 9.8m^2/s

Force = n * M * g = 0.25 * 0.043 * 9.8 = 0.10535 N

Radius of Circular Disc, r = 60mm = 6cm Torque, T = F * r = 0.10535 * 0.06 = 0.006321Nm = 0.064456 kgcm Factor of safety
 
FOS = 1.5

Required torque = T * FOS = 0.064456 * 1.5 = 0.096684 kgcm

Therefore , we require more than 1000 rpm DC motor for allowing balls.

### Motorsizing for the shooter
 
Approximate weight of one circular disc = 19.4g

Total weight of rotating part, M = 19.4g =0.0194kg

Coefficient of friction, n = 0.25 Coefficient of gravity, g = 9.8m^2/s

Force = n * M * g * r= 0.25 * 0.0194 * 9.8 * 4 = 0.19012 N

Radius of Circular Disc, r = 40mm = 4cm Torque, T = F * r = 0.19012 * 0.04 = 0.0076048 Nm = 0.0775474 kgcm Factor of safety
 
FOS = 1.5

Required torque = T * FOS = 0.0775474 * 1.5 = 0.1163211 kgcm

Therefore , we require more than 1000 rpm DC motor for shooting the balls.


### POWER CALCULATIONS

|Components	|Quantity	|Voltage (in Volts)	|Current (in mA)|
|---------------|---------------|-----------------------|---------------|
|DC motor	    |2	         |    12              | 	600|
|Arduino	    |1	         |    5-12              |     	60|
|PIR Sensor	   | 1	            | 5	                |      100|
|Buzzer	            |1	           |  5	                |      30|
|Total	        |   ---|	     ----               |    12V 600mA, 5v 190mA  |

Required Total Current of voltage 12v= 600 * 1.5 = 900mA

Required Total Current of voltage 5v= 190 * 1.5 = 285mA


Therefore, We need an adapter of 12v 1A and an adapter of 5v 0.5A