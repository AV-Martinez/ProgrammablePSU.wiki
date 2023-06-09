This project transforms a 16V 4.5A laptop computer power pack into a variable voltage, current-limiting, programmable Power Supply Unit. Features:

* Output: 0.5V to 15V in 500mV increments
* Current limiting: 0.1A to 4.5A in 50mA increments.
* Up to 10 programming steps defined and controllable via serial port.

## Operation

The 2-line display shows _Out_ and _Set_ values for voltage and current:

* _Set_ value refers to the selected output voltage or the selected maximum current.
* _Out_ value refers to the actual volts and amps values measured at the output terminals.

A push-button encoder controls all operations:

* Short encoder push: Output voltage and limiting current are selected via the encoder.
* Long encoder push: Enter/Exit menu mode to setup display contrast level and read/set program execution status.

If no current limiting, the _Out_ and _Set_ values for voltage should be equal (+/-100mV due to tolerances), and the measured _Out_ current will always be less than the _Set_ value.

If current limit is exceeded, the red LED above the encoder is lit and the _Out_ voltage value will be adjusted below the originally _Set_ value so that the _Out_ current value will equal the _Set_ current value.

## Serial port

Operation is also possible via the serial port located at the back of the unit. This is the serial menu which is shown when typing an empty line:

<code>Commands:
  setvolts [millivolts]         (5000)
  setamps  [milliamps]          (1000)
  pgm [list|edit|run|stop|help] (stopped)
  read
  limits
  calibration
</code>

### Programming mode

Up to 10 programming steps can be defined. Programming mode is initiated by typing <code>pgm edit</code>. Each line must include a line number (0..255) and a valid statement. It's suggested to enter line numbers as multiple of 10 so inserting additional statements is simplified. Valid statements are:

* setvolts  [millivolts] -- _Sets output voltage_
* setamps   [milliamps] -- _Sets limiting current_
* waitvolts [<|>] [millivolts] -- _Wait for output voltage to be less/more than value_
* waitamps  [<|>] [milliamps] -- _Wait for output current to be less/more than value_

An example of a script to charge a 2.7V supercapacitor at 1000mA:

<code>10 setvolts 2700
20 setamps 1000
30 waitamps < 100
</code>

### Calibration

The calibration procedure is needed to ensure maximum precision in the measured volts and amps values. It requires a resistive load of given max wattage and known ohms. The procedure will cycle through different output voltages asking the user for measured volts and amps values. In summary:

* First step: Introduce the load's watts and ohms value.
* Second step: Connect load and report measured volts and amps across.
* Third step: Disconnect load and report measured output voltage.

## Further details

* [Hardware design](https://github.com/AV-Martinez/ProgrammablePSU/wiki/Hardware-design)
* [Software design](https://github.com/AV-Martinez/ProgrammablePSU/wiki/Software-design)
* [Construction](https://github.com/AV-Martinez/ProgrammablePSU/wiki/Construction)


