 # Table of Contents
1. [Requirements](#requirements)
2. [Stepper Motor](#stepper-motor)
3. [DC Motor](#dc-motor)
4. [HX711 Weight Sensor](#weight-sensor)
5. [GUI](#preview)

## Requirements

There software is made up of 3 main components:
1. The ability to turn the paint to the correct position
2. Using the DC motor to dispense paint
3. Measuring the weight of the contents so that the correct amount is dispensed.

## Stepper Motor

## DC Motor

## HX711 Weight sensor

## GUI

The GUI (Graphical User Interface) has been developed using Qt. When opened, it shows the main window which introduces the user to our product. On the top right of the main window is the Perfect Colour logo which is displayed using the `QLabel` and `QPixmap` classes. Moreover, the GUI features an App Help and About menus which are accessed through the tab in order to assist the user with the use of the app. The "App Help" includes a brief navigation through the App, however, it is linked to the <a href="https://github.com/Pschiee/Perfect-Colour/wiki/User-Manual">User Manual Github Wiki</a> of the project in case the user needs more help. The "About" menu include a brief introduction of our product and the purpose of the project. Once again, it is linked to our <a href="https://github.com/Pschiee/Perfect-Colour">Github page</a> from which the user can learn more about the Perfect Colour product. These features have been added to the GUI using the `QMessageBox` class.

Furthermore, the main window of the app features push buttons which when clicked provide a variety of actions to the user. The first one is "Open Colour Window" which opens the Colour Dialog integrated using the `QColorDialog` class. Once the user selects the desired colour from the dialog it is transferred to the main window through a `QColor` class. This is then displayed as a background colour of a Text Edit section using the `QTextEdit` class. The user is restrained from typing in the Text Edit as this feature has been disabled.

The function of the "Browse" push button is to allow the user to access their computer database and be able to open their own photo. To allow this, the `QFileDialog` and `QFile` classes have been integrated in the Perfect Colour App. Once again, to display the image selected by the user `QLabel` and `QPixmap` class has been used. The user is able to select a colour of a pixel of the photo uploaded through a `QMouseEvent` and `QEvent` classes. These are included in another header file named `my_qlabel.h`. Through these classes, the "mouseMoveEvent", "mousePressEvent" and "leaveEvent" functions are enabled. These track the current position of the mouse arrow and display the corresponding colour in a text edit section on the right hand side. The text edit section has the same features as the one in the main window described above. The last colour selected by the user from the photo is displayed on the text edit section and once the user is happy with it they can proceed by pressing the "Confirm" button. This sends the user back to the main window where the last colour selected from the image is transferred into the text edit section.

In case the user is not happy with the colour they can click on the "Clear" button which returns the white background colour of the text edit.

Once the user is happy with the colour selected and displayed, they can proceed by clicking on the "Mix" button, this opens an input dialogue and is done through a `QInputDialog` class. This is where the user can select the amount of paint that they wish to dispense and click OK. After this step, the final step is to check the colour selected into the dialog box that comes up and press "Start mixing". This triggers the paint dispensing process by the Perfect Colour machine. The window comprises of a text edit box which shows what colour is being dispensed in real time. Moreover, it includes a `QCheckBox` class which operates in real time to tick the colours that have already been dispensed. Finally, this dialog window has a progress bar which states the progress made by the paint mixing machine depending on the paint that has been dispensed. This is enabled using the `QProgressBar` class.