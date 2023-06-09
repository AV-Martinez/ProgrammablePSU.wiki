The software can be compiled and uploaded from an adequate Arduino environment.

Three major classes sit at the core of the software:

* _UI_, in charge of detecting actions on the encoder and displaying information.
* _HW_, which measures voltage and current values, triggering current limitation when needed.
* _Program_, in charge of implementing the programming functionality.

The push-button enabled encoder is managed in the _InputDevice_ class. The software controlling the encoder itself is heavily based on the Encoder library available at [https://github.com/PaulStoffregen/Encoder](https://github.com/PaulStoffregen/Encoder).