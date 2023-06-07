This project transforms a 16V 4.5A laptop computer power pack into a variable voltage, current-limiting, programmable Power Supply Unit. Features:

* Output: 0.5V to 15V in 500mV increments
* Current limiting: 0.1A to 4.5A in 50mA increments.
* Up to 10 programming steps via serial port.

### Operation:

* Short encoder push: Output voltage and limiting current are selected via the encoder.
* Long encoder push: Enter/Exit menu mode to setup display contrast level and read/set program status.

Definitions:
* Set value: Output voltage or limited current.
* Out value: Measured volts or amps.

If no current limiting, the Out and Set values for voltage should be equal, and Out current always less than the Set value.

If current becomes limited, a red LED is lit and the Out voltage value is adjusted so that the Out current value never exceeds the Set current value.