The software (available [here](https://github.com/AV-Martinez/ProgrammablePSU/tree/main/Software)) can be compiled and uploaded from an adequate Arduino environment.

Three major classes sit at the core of the software:

* _UI_, in charge of detecting actions on the encoder and displaying information.
* _HW_, which measures voltage and current values, triggering current limitation when needed.
* _Program_, in charge of implementing the programming functionality.

The push-button enabled encoder is managed in the _InputDevice_ class. The encoder library at [https://github.com/PaulStoffregen/Encoder](https://github.com/PaulStoffregen/Encoder) has been slightly adapted and included in the software baseline to avoid introducing an extra dependency on the Arduino environment.