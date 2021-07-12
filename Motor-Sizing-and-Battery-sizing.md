###  Motor and battery sizing for targets

Approximate weight of one 10 cm PVC pipe = 60g 
Approximate weight of Shaft = 5g 
Approximate weight of pinion = 75g

Total weight of rotating part, M = 60 + 5 + 75 = 140g ~ 0.150kg

Coefficient of friction, n = 0.25 Coefficient of gravity, g = 9.8m^2/s

Force = n * M * g = 0.25 * 0.150 * 9.8 = 0.3675N

Radius of Disc, r = 100mm = 10cm Torque, T = F * r = 0.3675 * 0.1 = 0.03675Nm = 0.375kgcm Factor of safety, FOS = 1.5

Required torque = T * FOS = 0.375 * 1.5 = 5.6kgcm

Therefore , we require 200 rpm DC motor

POWER CALCULATIONS
|Components	|Quantity	|Voltage (in Volts)	|Current (in mA)|
|---------------|---------------|-----------------------|---------------|
|DC motor	    |1	         |    5                 | 	300|
|LED Bulbs	    |2	          |   5	                |        30|
|Arduino	    |1	         |    5-12              |     	60|
|PIR Sensor	   | 1	            | 5	                |      100|
|Buzzer	            |1	           |  5	                |      30|
|LCD DISPLAY         |1            |    5                |       1|
|Total	        |   ---|	     ----               |      521|

Required Total Current = 521 * 1.5 = 750mA

Therefore, We need an adapter of 5v 750 mA