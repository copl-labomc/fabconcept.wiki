This page has all the info on how to operate the fiber tower. If you are just drawing, this guide is for you. If you are the one maintaining or upgrading the tower, see the developper's manual.

## Assembling the preform

… Text to be completed from Sahar’s draft :)

The following nominal diameters can be assembled together relatively well, in order from best to worst, see the comments column for more details.

| OD test tube | ID test tube | Part # | OD clad tube | ID clad tube | Part # | Comments | 
| ----------- | ----------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| 16 mm | 14 mm | … | 19.05 mm (3/4") | 15.875 mm (5/8") | 8532K16 or 8532K17 | Occasional lumps in the cladding outer wall |
| 12 mm | 10.3 mm | … | 19.05 mm (3/4") | 12.7 mm (1/2") | 8532K15 | Occasional lumps in the cladding outer wall |
| 16 mm | 14.0 mm | … | 19.05 mm (3/4") | 12.7 mm (1/2") | 8532K15 | Hard to assemble since the core is about ~0.65 mm than the hole |
| 16 mm | 14.0 mm | … | … | 21.9 mm | … | Too much gap, way too uneven cladding |

Order links
**When you receive a McMaster-Carr order, label the tubes and rods at least with the polymer acronym so we know what they are even if they get mixed up.**
McMaster-Carr 
8532K15 [https://www.mcmaster.com/catalog/131/4119/8532K15](https://www.mcmaster.com/catalog/131/4119/8532K15)

## Installing the preform
To install the preform, use the preform holder to hold the preform in place in a way that it does not touch the inside of the oven. A weight should be attached to the bottom of the preform. The weight's attach point on the preform should be a little lower than the thermocouple yellow plug. If the preform is too high, the hole where the weight is attached might cause the preform to split in half when it begins to fall. One way to avoid this is to align the center of the preform with the thermocouple. To easily move the preform up and down, unscrew the top two screws on the metal cylinder that couples the motor to the lead screw and turn it. Tighten it up when it is in place.

If the preform isn't long enough to reach the preform holder, drill a hole in both ends. Fasten a weight on either end and insert one of the weights in the preform holder this will allow the preform to hang in the oven.


## Turning everything on
To turn on the tower, make sure the (purple) electronics box power cord is plugged into the power bar, then turn on the power bar. Turn on the switches for the oven and motors. This will send power to the motors and to the laser sensor as well as start heating the oven. Next, make sure the USB cable is plugged into the laptop computer and click on the "Launch fiber tower" executable. This will launch the control interface.
![IMG_0828](https://github.com/user-attachments/assets/69cbc3d5-758d-48c7-bd6e-b96e1f01b336)

## Heating the preform
Currently, the optimal temperature to draw at is 170 C or just above. Close the two irises as much as you can to stop turbulent air flow from interfering with the heating. The temperature setting can be adjusted with the temperature controller.

## Drawing the fiber
Once the weight starts falling, let the fiber stretch itself until it is thin enough to fit in the capstan and start its motor. Once the tip reaches the spool, use a piece of tape to secure it to the spool. Cut the large bottom part of the fiber that is attached to the weight. You can control the capstan and preform speed manually with the potentiometers or you can use the automatic mode by sending a desired diameter. In automatic mode, the theoretical speeds are calculated to draw a fiber with a certain diameter. To use it, the preform's diameter needs to be changed in the config file. The other settings in the config are optimized and should not be modified unless you know what you are doing.

If the spool starts pulling on the fiber and causing it to be under tension, use the spool speed adjustment slider in the software to slow down the spool rotation. The sweet spot when pulling at a capstan speed of about 150 is -2.6%, but this may vary depending on the speed set on the potentiometer.

<img width="485" height="420" alt="Fiber_tower_software" src="https://github.com/user-attachments/assets/37edfa1a-5ca4-40ba-b20f-8fb1f0ee73c4" />

## Do NOT forget to turn EVERYTHING off when you leave! ##
Even the motors overheat when they are left under power. 