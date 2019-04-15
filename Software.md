 # Table of Contents
1. [Requirements](#requirements)
2. [Stepper Motor](#stepper-motor)
3. [DC Motor](#dc-motor)
4. [HX711 Weight Sensor](#hx711-weight-sensor)
5. [Threading](#threading)
6. [GUI](#gui)
7. [Unit tests](#unit-tests)
8. [Libraries](#libraries)
9. [Further reading](#further-reading)

## Requirements

There software is made up of 3 main components:
1. The ability to turn the paint to the correct position
2. Using the DC motor to dispense paint
3. Measuring the weight of the contents so that the correct amount is dispensed.
4. A GUI with the ability to select the colour wanted from either a colour selection panel of an image.

## Stepper Motor

Due to the mechanical design, the motor required the capability to rotate accurately to angles of 18 degrees. The stepper motor chosen has a step angle of 1.8 degrees (for more information about the motor [click here](https://github.com/Pschiee/Perfect-Colour/wiki/Electronic-Design). This is achieved by turning the coils on and off alternately. A class `Motor` is used which contains 6 methods used to control the motor. The first method `Motor::init(int input1, int input2, int input3, int input4, int firstenable, int secondenable, int speed)` requires the input pins that the motor is connected to on the raspberry pi to be defined. Note that these use the wiringPi pin configuration. The speed is also required as this determines how fast that the motor will rotate. Contained within this method are the initialisation of these output pins to the motor and setting the enable pins high so the motor can begun operation.

The are four methods to control each step of the motor. `Motor::step1()`,`Motor::step2()`,`Motor::step3()`,`Motor::step4()` all set high a different coil on the motor which in turn steps the motor. These must be called sequentially for smooth operation. Because of the application of this system, it is required to turn in 72 degree intervals and therefore the final method `Motor::rotate()` does this. A full call of the 4 steps described above rotates the motor 7.2 degrees and so a for loop is used to perform these steps for a total of 10 times each.

## DC Motor

The DC motor requires 3 different modes of operation. `DCMotor::forward()` which rotates the DC motor down towards the syringes to dispense paint. `DCMotor::backward()` which reverses the motor and `DCMotor::stop()` which stops the motor rotating. These can all be used to control the dispensing of paint and returning the motor to the original position.

## HX711 Weight sensor

A library (see below) is used in the operation of the weight sensor. During initial use, a calibration step is required. This can be done in the follow way: 
1. Print the values returned by `HX711::read_average()` which takes a running average (default of 10 samples) of the raw input data. Record this value as this is the `offset` of the system. 
2. Add a known weight to the scale. Record the difference between this value and the original value. Then a ratio can be obtained by `ratio = difference/known_weight`. 

The class `HX711` has 3 methods. This first method is ` weight::init` which initialises the HX711 using the values obtained through calibration. Calling `HX711::set_scale(ratio)` and `HX711::set_offset(offset)` calibrates the system for use. The following method is `weight::get_initial(float maximum)` which is required to ensure that the initial value is reasonable and the system can operate. It measures the current weight and checks to see if this is a sensible value. To determine if it a sensible value, there is a check to see if the initial weight of the system is within a gram of the expected value. This expected value is determined by assuming the original weight is 0 with a 1 gram tolerance. Through testing, most incorrect values were more than 10 grams that the real weight and so with a 1 gram tolerance this process filters out any incorrect values.

The final method is `weight::getWeight()` which is used to return the current weight. This method also utilises checks to ensure that the values are accurate. Firstly, it compares the difference between the current weight and the previous weight. During any normal usage of the system, the change of weight between samples will not be greater than 2 grams and so any value greater than this is assumed to be incorrect. All of the correct values are then passed into a running average where the average of 5 samples is taken and then returned.

The HX711 used in the weight sensing does not use any protocol. Instead it relies on the two pins PD_SCK and DOUT for data retrieval. When data is not ready for retrieval, DOUT is high and PD_SCK should be low. When DOUT goes low the data is ready to be retrieved. By applying 25-27 clock pulses, data is shifted out. Every clock pulse shifts another bit of data out starting with the MSB first. Once all the bits have been retrieved, the DOUT pin is pulled back high again. The gain can also be controlled with these clock pulses. For further information on the control of the HX711 chip, view the data sheet [here](https://cdn.sparkfun.com/datasheets/Sensors/ForceFlex/hx711_english.pdf)

## Threading

A thread is required whilst sampling and comparing the weight sensor output to the desired amount of paint as without it, the main GUI will crash. This thread is achieved using a C++ thread library developed by Bernd Porr (see below). A separate thread is created for each paint colour. When a thread is created (for example `myThread dispense_white(white,maximum);`), the amount of the colour wanted in grams and the maximum expected weight used in determining if the initial value is incorrect are input. Once initialised, the desired colour thread can be ran which will dispense the paint by controlling the dc motor and measuring the output weight and then rotate the stepper motor to the next location.

## GUI

The GUI (Graphical User Interface) has been developed using Qt. When opened, it shows the main window which introduces the user to our product. On the top right of the main window is the Perfect Colour logo which is displayed using the `QLabel` and `QPixmap` Widgets. Moreover, the GUI features an App Help and About menus which are accessed through the tab in order to assist the user with the use of the app. The "App Help" includes a brief navigation through the App, however, it is linked to the <a href="https://github.com/Pschiee/Perfect-Colour/wiki/User-Manual">User Manual Github Wiki</a> of the project in case the user needs more help. The "About" menu include a brief introduction of our product and the purpose of the project. Once again, it is linked to our <a href="https://github.com/Pschiee/Perfect-Colour">Github page</a> from which the user can learn more about the Perfect Colour product. These features have been added to the GUI using the `QMessageBox` class.

Furthermore, the main window of the app features push buttons which when clicked provide a variety of actions to the user. The first one is "Open Colour Window" which opens the Colour Dialog integrated using the `QColorDialog` class. Once the user selects the desired colour from the dialog it is transferred to the main window through a `QColor` class. This is then displayed as a background colour of a Text Edit section using the `QTextEdit` Widget. The user is restrained from typing in the Text Edit as this feature has been disabled.

The function of the "Browse" push button is to allow the user to access their computer database and be able to open their own photo. To allow this, the `QFileDialog` and `QFile` classes have been integrated in the Perfect Colour App. Once again, to display the image selected by the user `QLabel` and `QPixmap` Widgets have been used. The user is able to select a colour of a pixel of the photo uploaded through a `QMouseEvent` and `QEvent` classes. These are included in another header file named `my_qlabel.h`. Through these classes, the "mouseMoveEvent", "mousePressEvent" and "leaveEvent" functions are enabled. These track the current position of the mouse arrow and display the corresponding colour in a text edit section on the right hand side. The text edit section has the same features as the one in the main window described above. The last colour selected by the user from the photo is displayed on the text edit section and once the user is happy with it they can proceed by pressing the "Confirm" button. This sends the user back to the main window where the last colour selected from the image is transferred into the text edit section.

In case the user is not happy with the colour they can click on the "Clear" button which returns the white background colour of the text edit.

Once the user is happy with the colour selected and displayed, they can proceed by clicking on the "Mix" button, this opens an input dialogue and is done through a `QInputDialog` Widget. This is where the user can select the amount of paint that they wish to dispense and click "OK". After this step, the final step is to check the colour selected into the dialog box that comes up and press "Start mixing". This triggers the paint dispensing process by the Perfect Colour machine. The window comprises of a text edit box which shows what colour is being dispensed in real time. Moreover, it includes a `QCheckBox` class which operates in real time to tick the colours that have already been dispensed. Finally, this dialog window has a progress bar which states the progress made by the paint mixing machine depending on the paint that has been dispensed. This is enabled using the `QProgressBar` Widget.

## Unit tests

Three unit tests have been designed with different purposes. The first one (test_weight.cpp) tests the weight sensor. This is particularly useful as it determines whether or not calibration has been done to an adequate level and will pass or fail accordingly. If the reading without any weights on is greater than 0.3 then it is assumed calibration is not successful and it should be re-done. Once calibration testing has been done, the next stage of testing is the weight test- Placing a known weight on the scale and checking whether the value outputted is correct. If this does not pass the test then re calibration should be done as it is likely that the ratio value is incorrect.

A unit test for the paint calculations has also been designed. It compares the amount of each colour that should be dispensed to the amount of paint that is calculated by the program as it is crucial that these are the same. If this test fails then the colour will be incorrect.

The final unit test focuses on the operation of the carousel and rotating the paints. The time between each step of the motor is known and therefore the time for a full revolution can be calculated. During the unit test, the time calculated is compared to the actual time for a full revolution and will pass the test if they are within 50 ms of each other. If the time it takes to rotate is greater than 50 ms then it will fail the test. 

## Libraries

* C++ thread library by Bernd Porr: 
<a href="https://github.com/berndporr/cppThread.git">C++ Thread, Bernd Porr</a>

* HX711 Library by aguegu: <a href="https://github.com/aguegu/ardulibs.git">HX711, Aguegu</a>

Additional native C++ and QT libraries were also used.

## Further Reading

For further reading and detailed documentation on the classes, their functions and their members please [click here](https://pschiee.github.io/Perfect-Colour/html/index.html)



 <p align="right">
 <img src="https://github.com/Perfect-Colour/Perfect-Colour/blob/master/Images/Perfect_Colour_Logo_01.png" 
	 title="Perfect Colour" width="70" height="70" ></a></p>