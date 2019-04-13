## 1. Requirements

The initial electronic design was driven by the current requirements of the project. The features below were deemed the optimal for the purpose of the project:

- **Weight sensor:** this is the most important feature of the Perfect Colour project as it directly reflects the real time responsiveness of the system. It is required in order to measure the weight of the paint dispensed from each syringe and the total weight of the paint dispensed. The main requirements for this feature were that it measures precisely and has maximum limit which is not too high which would be unnecessary considering that the total weight of paint dispensed would be ~20-30 grams.

- **DC motor:** this will be used as a linear actuator which will push against the top of the syringe to dispense the amount of paint required from each colour. The main requirements when selecting the appropriate motor were for it to spin slowly enough to allow enough time for the weight sensor to respond to the change in weight and be able to spin in both directions so that it can return to its initial position after the required amount of paint has been dispensed.

- **Stepper motor:** this will be used to spin the carousel with the syringes (containing different colours of paint) so that the paint can be dispensed in a single container. The five syringes in the design are placed on a circular plate with equal distances between them, i.e. the angle between the centre lines of each two neighbouring syringes is 72 degrees. The stepper motor selected for the project has steps of 1.8 degrees which allow it to rotate and stop at the right positions to dispense each colour.

## 2. Prototypes

Initially, it was considered that there should be a prototype schematic and PCB designed to accommodate for each electronic feature of the project (weight sensor, DC motor and stepper motor). This would allow the testing to be completed on each part and if there are any discrepancies these can be addressed for the final design.

**Weight sensor**

The electrical design of the weight sensor was determined by the chip chosen. This is HX711 as it is a precision 24-bit analogue-to-digital converter (ADC) and designed for precise measurements from a load cell. It has input Channels A and B from which only A will be used for this project. The operational supply voltage of 2.6-5.5V is suitable for supplying it straight for the 5V DC pin (pin number 2) from the Raspberry Pi.

For the prototype, there are two 4-pin MOLEX connections used which will be connected to the Raspberry Pi and the load cell through jumper cables.

(Reference: https://www.sunrom.com/p/loadcell-sensor-24-bit-adc-hx711?fbclid=IwAR1Pt7weOizrl69Z0BOcsaCp5yHf_VqiHNaH7mKQHKF2QiYK1tnmVViblnE )

**DC motor**

For the DC motor, there was no prototype schematic and PCB created as the one used for the stepper motor can be used for the initial testing. Both motors require identical chips (L298), however, the DC motor only requires a single H-bridge rectifier.

**Stepper motor**

decoupling capacitors


## 3. Final Design

For the final design, it was decided that a PCB should be designed to fit on top of the Raspberry Pi (as a shield). This would combine all designs previously used on one double-sided board. 



**- First Prototype:**
The first version of the PCB...
<p align="left">
	<img src="https://github.com/Pschiee/Perfect-Colour/blob/master/Images/PCB%20Draft.jpg" 
	 title="PCB Draft" width="600" height="350" ></a></p>

Chnages...? (Silviya)
**- Final Design:**

The final design can be seen on the following images: 

<p align="left">
	<img src="https://github.com/Pschiee/Perfect-Colour/blob/master/Images/PCB%20Final%20Design%201.jpg" 
	 title="PCB Final Design 1" width="500" height="350" ></a></p>

<p align="left">
	<img src="https://github.com/Pschiee/Perfect-Colour/blob/master/Images/PCB%20Final%20Design%202.jpg" 
	 title="PCB Final Design 1" width="600" height="350" ></a></p>

Once manufactured, it looked like the following:

<p align="left">
	<img src="https://github.com/Pschiee/Perfect-Colour/blob/master/Images/Final%20PCB%20Manufactured%201.jpg" 
	 title="PCB Final Design 1" width="350" height="350" ></a></p>