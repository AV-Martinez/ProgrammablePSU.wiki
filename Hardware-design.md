Hardware design is based on the original work by Steve Weber (KD1JV) available [here](https://www.farcircuits.net/kd1jv%200-14v%202%20a%20ver%202%20power%20supply.pdf), a copy of which is also kept [here](https://github.com/AV-Martinez/ProgrammablePSU/blob/main/Docs/kd1jv%200-14v%202%20a%20ver%202%20power%20supply.pdf) for convenience.

This is the basic control circuit (edited with https://www.digikey.com/schemeit/project/):

![Basic control circuit](https://github.com/AV-Martinez/ProgrammablePSU/blob/main/Docs/Core%20circuit.png)

As in the original design, voltage regulation is accomplished by a MOSFET which is controlled by the output of a voltage comparator (lower part of LM358). Differently to the original design, the voltage setting is not done via a potentiometer, but via a DAC which is controlled from an ATMega328 microcontroller, which will also be in charge of performing current limitation when needed.

The DAC is an 8-bit R-2R design. This allows for a very fast response at the expense of a lower resolution which could have been improved via a 12- or 16- bit I2C or SPI unit. Faster response is needed in current limiting mode to minimize output voltage ripple.

The current sensing circuitry (built around the 0.1R 5W resistor and the upper LM358 configured as 10x differential amplifier) follows very much the original design. Current limitation is accomplished by monitoring its output (fed to one of the ADCs in the ATMega328 -- _"ADCi"_) and lowering the R-2R DAC setting as needed.

Output voltage is measured by a 51K/20K voltage divider which is fed to one of the ADCs in the ATMega328 (_"ADCv"_).

Two voltage regulators provide specific voltages to other sections of the circuit:

* 5V used to feed the ATMega328 microcontroler.
* 3V3 used to feed the I2C 2-line display (note voltage conversions are needed).

The ATMega328 microcontroler (not shown in the diagram) is in charge of monitoring the ADCi and ADCv values, driving the R-2R DAC, displaying information and reading actions on the push-button equipped encoder.


