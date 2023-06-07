This project transforms a 16V 4.5A laptop computer power pack into a variable voltage, current-limiting, programmable Power Supply Unit. Features:

* Output: 0.5V to 15V in 500mV increments
* Current limiting: 0.1A to 4.5A in 50mA increments.
* Up to 10 programming steps via serial port.

### Operation:

The 2-line displays Out and Set values for voltage and current:

* Set value refers to the fixed output voltage or the fixed maximum current.
* Out value refers to the actual volts and amps values measured at the output terminals.

A push-button encoder controls all operations:

* Short encoder push: Output voltage and limiting current are selected via the encoder.
* Long encoder push: Enter/Exit menu mode to setup display contrast level and read/set program status.

If no current limiting, the Out and Set values for voltage should be equal, and Out current always less than the Set value.

If current becomes limited, a red LED is lit and the Out voltage value is adjusted below the Set value so that the Out current value never exceeds the Set current value.

