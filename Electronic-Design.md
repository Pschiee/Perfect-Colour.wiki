# Table of Contents
1. [Requirements](#requirements)
2. [Prototypes](#prototypes)
3. [Final Design](#final-design)
4. [Manufactured Design](#manufactured-design)


## Requirements

The initial electronic design was driven by the current requirements of the project. The features below were deemed the optimal for the purpose of the project:

- **Weight sensor:** this is the most important feature of the Perfect Colour project as it directly reflects the real time responsiveness of the system. It is required in order to measure the weight of the paint dispensed from each syringe and the total weight of the paint dispensed. The main requirements for this feature were that it measures precisely and has maximum limit which is not too high which would be unnecessary considering that the total weight of paint dispensed would be ~20-30 grams.

- **DC motor:** this will be used as a linear actuator which will push against the top of the syringe to dispense the amount of paint required from each colour. The main requirements when selecting the appropriate motor were for it to spin slowly enough to allow enough time for the weight sensor to respond to the change in weight and be able to spin in both directions so that it can return to its initial position after the required amount of paint has been dispensed.

- **Stepper motor:** this will be used to spin the carousel with the syringes (containing different colours of paint) so that the paint can be dispensed in a single container. The five syringes in the design are placed on a circular plate with equal distances between them, i.e. the angle between the centre lines of each two neighbouring syringes is 72 degrees. The stepper motor selected for the project has steps of 1.8 degrees which allow it to rotate and stop at the right positions to dispense each colour.

## Prototypes

Initially, it was considered that there should be a prototype schematic and PCB designed to accommodate for each electronic feature of the project (weight sensor, DC motor and stepper motor). This would allow the testing to be completed on each part and if there are any discrepancies these can be addressed for the final design.

**Weight sensor**

The electrical design of the weight sensor was determined by the chip chosen. This is HX711 as it is a precision 24-bit analogue-to-digital converter (ADC) and designed for precise measurements from a load cell. It has input Channels A and B from which only A will be used for this project. The operational supply voltage of 2.6-5.5V can be supplied by the 5V DC pin (pin number 2) from the Raspberry Pi.

For the prototype, there are two 4-pin MOLEX connectors used which are connected to the Raspberry Pi and the load cell through jumper cables.

The weight sensor used for the design is shown on the figure below:

<p align="left">
	<img src="https://github.com/Pschiee/Perfect-Colour/blob/master/Images/load_cell.jpg" 
	 title="Load cell" width="500" height="450" ></a></p>

(Reference: <a href="https://www.sunrom.com/p/loadcell-sensor-24-bit-adc-hx711?fbclid=IwAR1Pt7weOizrl69Z0BOcsaCp5yHf_VqiHNaH7mKQHKF2QiYK1tnmVViblnE">Loadcell sensor 24 bit ADC - HX711</a> and data sheet)

**Stepper motor**

The stepper motor selected for the project requires a 12V supply. The initial design is using a power supply for testing. However, the final design will implement batteries through which the motor will be driven. Therefore, the user would be able to operate the paint dispenser anywhere. The prototype electrical design implements a through hole L298 motor driver chip as it is available at the electronics store. It requires two H-bridge diode rectifiers for the output signal to drive the motor. The design features two pairs of decoupling capacitors (one electrolytic and one ceramic in parallel connected to ground). These are used to reduce the background noise/white noise (50Hz) of the system. Moreover, there is a heat sink implemented due to the amount of heat dissipated by the motor driver during the operation of the stepper motor.

All components used within the prototype design of the electrical circuit are through hole due to their cost and availability at the electronics store.
For the prototype, there are five 2-pin and one 4-pin MOLEX connectors used which are connected to the Raspberry Pi and the stepper motor through jumper cables.

The stepper motor selested for the project can be seen below:

<p align="left">
	<img src="https://github.com/Pschiee/Perfect-Colour/blob/master/Images/stepper_motor.jpg" 
	 title="Stepper motor" width="600" height="450" ></a></p>

(Reference: <a href="https://docs-emea.rs-online.com/webdocs/0060/0900766b80060c26.pdf?fbclid=IwAR3hdhfM-o9xZCkCZgcE4ycJ9Ov-PVhEaItQWZCVPQZEZJXUue8O50hGyx8">Dual Full-bridge Driver</a>)

**DC motor**

For the DC motor, there was no prototype schematic and PCB created as the one used for the stepper motor could be used for the initial testing. Both motors require identical chips (L298), however, the DC motor only requires a single H-bridge rectifier.
Through testing this prototype design, it was found that it can operate at a maximum of 6V and a minimum of as little as 1-2V. Therefore, it was decided that for the final design it would be powered by the Raspberry Pi using the 5V pin supply (pin number 4).

The DC motor selected for the project can be seen below:

<p align="left">
	<img src="https://github.com/Pschiee/Perfect-Colour/blob/master/Images/DC_motor.jpg" 
	 title="DC motor" width="500" height="450" ></a></p>

(Reference: <a href="https://www.amazon.co.uk/Motor-Screw-Thread-Output-500RPM/dp/B0753H9G4Q/ref=sr_1_8?ie=UTF8&qid=1548698092&sr=8-8&keywords=linear%2Bactuator&th=1">DC 6V Gear Motor</a>)

**Schematics and PCB Prototypes**

The schematic prototype created for the weight sensor can be found <a href="https://github.com/Pschiee/Perfect-Colour/tree/master/Documentation/Schematics/Weight_Sensor_Prototype"> HERE</a>.
The schematic prototype created for the stepper and DC motor can be found <a href="https://github.com/Pschiee/Perfect-Colour/tree/master/Documentation/Schematics/Stepper_Motor_Prototype"> HERE</a>.

The PCB prototype designs are available <a href="https://github.com/Pschiee/Perfect-Colour/tree/master/Documentation/PCB_Design/PCB_Prototypes/Weight_Sensor"> HERE </a> for the weight sensor and <a href="https://github.com/Pschiee/Perfect-Colour/tree/master/Documentation/PCB_Design/PCB_Prototypes/Stepper_Motor"> HERE </a> for the stepper/DC motor.

The figures <a href="https://github.com/Pschiee/Perfect-Colour/tree/master/Documentation/PCB_Design/PCB_Photos/Prototypes"> HERE</a> show the manufactured PCB prototype for the weight sensor and the stepper/DC motor.

## Final Design

For the final design, it was decided that a PCB should be designed to fit on top of the Raspberry Pi (as a shield). This would combine all designs previously used on one double-sided board. The schematic created is available <a href="https://github.com/Pschiee/Perfect-Colour/blob/master/Documentation/Schematics/PDF_Schematics/Pi_PCB_Final.pdf"> HERE</a>.

The main change in the design is that all through hole components used from the electronics store have been replaced by a surface mount version which allows a double-sided board to be designed that fits on top of the Raspberry Pi with identical dimensions.

The final PCB design is shown on the figure below:

<p align="left">
	<img src="https://github.com/Pschiee/Perfect-Colour/blob/master/Documentation/PCB_Design/Pi_Shield_PCB/Raspberry_Pi_Shield.PNG" 
	 title="PCB Pi Shield" width="600" height="450" ></a></p>

## Manufactured Design

The final PCB manufactured can be seen on the following images:

<p align="left">
	<img src="https://github.com/Pschiee/Perfect-Colour/blob/master/Documentation/PCB_Design/PCB_Photos/Pi_Shield/Pi_Shield_on_Pi.jpg" 
	 title="PCB Final Design" width="600" height="450" ></a></p>

<p align="left">
	<img src="https://github.com/Pschiee/Perfect-Colour/blob/master/Documentation/PCB_Design/PCB_Photos/Pi_Shield/Pi_Shield_Bottom_Side.jpg" 
	 title="PCB Final Design 2" width="600" height="450" ></a></p>

 <p align="right">
 <img src="https://github.com/Perfect-Colour/Perfect-Colour/blob/master/Images/Perfect_Colour_Logo_01.png" 
	 title="Perfect Colour" width="70" height="70" ></a></p>