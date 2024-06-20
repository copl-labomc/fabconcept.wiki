This document identifies the components necessary for the design of the plastic fiber tower. There will be a section dedicated to the storage of parts for the design of the machine. For usage instructions, see the Equipment table in the Inventaire base on Airtable.

# **Preform Feeding:**

This section includes all the parts used to insert the preform into the furnace.

### Preform Holder:
A temporary preform holder holds the preform in place. It is attached to the lead screw and can move up and down. At max speed, the linear speed is 0,17 mm/s.

### Motor:
A stepper motor is coupled with a lead screw that allows moving the centralization system platform from top to bottom to insert the preform into the furnace. This system must be powerful and rigid enough so that the force applied during fiber drawing does not impact the preform feeding rate. The preform is smoothly guided into the furnace.

### Furnace:
The furnace is powered by an Omron G3PW temperature controller, maintaining a constant temperature of 280°C. This part is independent of the rest of the system and is activated by plugging the labeled electrical wire (I don't remember which) into a power outlet.

# Fiber Drawing:

## Measurement Tools:
Small changes in the composition of the preform, gas flow rate, etc., alter the fiber diameter when it is drawn. Therefore, it is necessary to continuously check the fiber condition with various measuring tools.

### Diameter Measurement:
The fiber diameter must be continuously measured to adjust the drawing speed. This measurement is done using the Keyence IG-010 laser sensor. It is aligned using two 3D-printed holders.

### Thermometer:
The temperature controller measures the temperature with a thermocouple and keeps it constant.

### Capstan:
A second motor drives two wheels. This part, called the capstan, draws the fiber at a constant speed when it is pinched between the two wheels. Currently, the motor is too slow, and the drawing is done manually.

### Spool:
A spool for winding the newly drawn fiber is located below the capstan. It is automatic and turned with a stepper motor. The 3d-printed adpaters for the motor currently supports only one type of spool. 

# System Control:

### M415B Stepper Motor Driver:
The motors are powered by M415B drivers. They are currently configured at a maximum current of 0.42A and no microstepping.

### Power Supply:
The power for the motors and the sensor is provided by the Keyence CA-U4 source. This source has an output of 24V and a maximum current of 6.5A.

### Arduino:
The motors are controlled by an Arduino UNO. The preform motor is connected to pins 4 and 5, while the capstan motor is connected to pins 2 and 3. Two potentiometers, connected to pins A0 and A1, are used to adjust the motor speeds. The laser sensor is connected to pin A2. The AccelStepper library is used for motor control.

### GUI (Graphical User Interface):
The Arduino is connected to a laptop displaying the control graphical interface. The computer communicates with the Arduino module via Serial communication. It receives the speed of the two motors and the diameter measured by the laser sensor. The interface includes buttons to start and stop the motors, and the speed of the two motors is also displayed.

### Functional Diagram:
![Diagramme fonctionnel](https://github.com/copl-labomc/fabconcept/assets/151687285/71866a91-7a97-4be3-82f0-f7d5a1e8f4a5)

# Ideas Not Yet Implemented:
- Tensiometer to measure the fiber tension
- Support counterweight for tower stability

### Tower Structure (Whatever that means):
Support Base: The support base is a large plate with an anchorage for inserting optical breadboards. A counterweight (the optical breadboard acts as a weight) will need to be placed to ensure the tower structure is stable. Adding an optical rail for support and additional measurement equipment would be interesting.
