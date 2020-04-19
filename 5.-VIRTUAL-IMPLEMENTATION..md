
# Virtual implementation


# 1.HANDLING UNIT.
## CIRCUIT DIAGRAM OF HANDLING UNIT.
![Screenshot (32)](https://user-images.githubusercontent.com/60043925/79300556-bca8d780-7f04-11ea-8166-7a5a3b461281.png)





 







 

## 3D MODEL OF HANDLING UNIT 

![WhatsApp Image 2020-04-19 at 2 52 40 PM](https://user-images.githubusercontent.com/60043925/79684483-58ad4880-824f-11ea-864e-f958fc75835b.jpeg)


## STATEFLOW OF HANDLING UNIT.
![WhatsApp Image 2020-04-12 at 12 23 07 PM](https://user-images.githubusercontent.com/60043925/79300618-e3ffa480-7f04-11ea-969c-3106a002c800.jpeg)




# 2.SENSING UNIT.
## CIRCUIT DIAGRAM OF SENSING UNIT.
![](https://user-images.githubusercontent.com/60043925/74746692-d4a90580-528b-11ea-9538-8d58a49b7940.png)

## STATEFLOW OF SENSING UNIT.

![Screenshot (48)](https://user-images.githubusercontent.com/60094519/75664296-3f990a00-5c98-11ea-9860-ff9db5d36cd0.png)






# 3.LAUNCHING UNIT
## CIRCUIT DIAGRAM OF LAUNCHING UNIT
![Screenshot (25)](https://user-images.githubusercontent.com/60043925/75845814-49d61800-5e00-11ea-94a8-623db0cb728b.png)


 
## 3D MODEL OF LAUNCHING UNIT

![WhatsApp Image 2020-02-18 at 8 15 52 PM](https://user-images.githubusercontent.com/60043925/74747029-4e40f380-528c-11ea-8692-807c972d6d64.jpeg)


## STATEFLOW OF LAUNCHING UNIT
![Screenshot (43)](https://user-images.githubusercontent.com/60043925/79684834-015ca780-8252-11ea-9471-a516d2fc6950.png)









# BALL LAUNCHER(ASSEMBLED UNIT)
## 3-D DIAGRAM.
![WhatsApp Image 2020-03-02 at 4 37 30 PM](https://user-images.githubusercontent.com/60043925/75671231-4af23280-5ca4-11ea-878b-d2c9e0cb61a0.jpeg)

# CIRCUIT DIAGRAM OF ASSEMBLED UNIT.
![Screenshot (31)](https://user-images.githubusercontent.com/60043925/79300725-3214a800-7f05-11ea-9bbf-e1aa37ff9da8.png)
# STATEFLOW.
![Screenshot (44)](https://user-images.githubusercontent.com/60043925/79684848-15080e00-8252-11ea-8615-619173992dc6.png)



# BILL OF MATERIALS
## SUBSYSTEM 1.
|SL NO|PART NAME|MATERIAL WITH WHICH THE PART IS MADE UP OF|SPECIFICATION OF THE PART|QUANTITY REQUIRED|FABRICATION PROCESS IF NEEDED|
|-----|---------|--------|-----|--|---|
|1|SERVO MOTOR|PALSTIC||1| |
|2|BALL COLLECTOR|PLASTIC|DIAMETER OF 5 cm|1| |
|3|SET OF 9 PING PONG BALLS|RUBBER|DIAMETER OF 4 cm|1| |
|4|PVC PIPE|POLY VINYL CHLORIDE|DIAMETER OF 7 cm|1| |

## SUBSYSTEM 2.
|SL NO|PART NAME|MATERIAL WITH WHICH THE PART IS MADE UP OF|SPECIFICATION OF THE PART|QUANTITY REQUIRED|FABRICATION PROCESS IF NEEDED|
|-----|---------|--------|-----|--|---|
|1|IR SENSOR|CIRCUIT||1| |
|6|LED BULB|||1| |
## SUBSYSTEM 3.
|SL NO|PART NAME|MATERIAL WITH WHICH THE PART IS MADE UP OF|SPECIFICATION OF THE PART|QUANTITY REQUIRED|FABRICATION PROCESS IF NEEDED|
|-----|---------|--------|-----|--|---|
|1|POTENTIOMETER|||1||
|2|L298n MOTOR DRIVER|||1||
|3|WHEELS||DIAMETER OF 5 cm|1||
|4|DC MOTOR HOLDER|ACRYLIC SHEET|LENGTH OF 18 cm * WIDTH OF 7 cm|2|LASER CUTTING AND FINISHING|
|5|DC MOTORS|||2||
|6|NUTS AND BOLTS||LENGTH OF 10 mm|10||


# FUNCTION SPECIFICATIONS.
|s1.no|Functions|Specifications|
|-----|---------|--------------|
|1|Store balls|Store maximum of 7 balls .Length of the cylindrical pipe is 10 cm and ball collector of radius 4 cm|
|2|Ball releasing|servo motor releases the ball at interval of 1 sec|
|3|Indicate the ball passing| IR sensor Senses the ball,gives the output 1 and  led indicates for 2 sec|
|4|Speed variation| Two speed are available one is high and other low|
|5|Rotation speed|Motor rotates at 1000 rpm and perfectly projects the ball|
|6|Launching distance|The minimum launching distance is 5 meter and maximum 10 meter|


# MOTOR SIZING AND BATTREY SIZING.

## DC motor
## Motor sizing
WEIGHT OF THE BALL IS=5 *10^-3 kg.

DIAMETER OF THE BALL IS=5 cm.

TORQUE=m*g*D/2

TORQUE=(5 * 10^-3 * 10 * 5)/2

TORQUE=0.125 kg-cm.

REQUIRED RPM OF THE MOTOR IS N=1000 rpm.
## BATTERY SIZING

Power = (2 * pi * N * T)/60 = (2 * 3.14 * 1000*0.125)/60
= 13.083 Watt

## SERVO MOTOR

TORQUE=10 Kg-cm.

OPERATING SPEED=0.2 degree/sec.

REQUIRED RPM OF THE MOTOR N =0.2*0.8=0.16
## BATTERY SIZING
Power = (2 *pi * N * T)/60 = (2 * 3.14 * 0.16 * 10* (10^-2))/60
= 0.00167 Watt
## TOTAL POWER CONSUMPTION
P=0.0167+13.083
P=13.084

## SUPPLIED VOLTAGE IS 12 V.

ZIP FOLDER CONSISTING THE ASSEMBLY AND PARTS.
[ASSEMBLED PARTS.zip](https://github.com/I-Division-2019-20-Even/Repo-05/files/4496043/ASSEMBLED.PARTS.zip)
