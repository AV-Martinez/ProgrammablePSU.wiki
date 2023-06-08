This project transforms a 16V 4.5A laptop computer power pack into a variable voltage, current-limiting, programmable Power Supply Unit. Features:

* Output: 0.5V to 15V in 500mV increments
* Current limiting: 0.1A to 4.5A in 50mA increments.
* Up to 10 programming steps defined and controllable via serial port.

### Operation

The 2-line display shows _Out_ and _Set_ values for voltage and current:

* _Set_ value refers to the selected output voltage or the selected maximum current.
* _Out_ value refers to the actual volts and amps values measured at the output terminals.

A push-button encoder controls all operations:

* Short encoder push: Output voltage and limiting current are selected via the encoder.
* Long encoder push: Enter/Exit menu mode to setup display contrast level and read/set program execution status.

If no current limiting, the _Out_ and _Set_ values for voltage should be equal (+/-100mV due to tolerances), and the measured _Out_ current will always be less than the _Set_ value.

If current limit is exceeded, the red LED above the encoder is lit and the _Out_ voltage value will be adjusted below the originally _Set_ value so that the _Out_ current value stays below the _Set_ current value.

### Further details

* [Hardware design](https://github.com/AV-Martinez/ProgrammablePSU/wiki/Hardware-design)
* [Software design](https://github.com/AV-Martinez/ProgrammablePSU/wiki/Software-design)
* [Construction](https://github.com/AV-Martinez/ProgrammablePSU/wiki/Construction)


