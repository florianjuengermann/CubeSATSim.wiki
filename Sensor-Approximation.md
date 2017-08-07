# Overview
Since the Cubesat's dynamics simulation is required to represent the real circumstances as precise as possible, also the characteristics of various onboard-instruments need to be taken into account when it comes to attitude determination.

To imitate the sensor readings in space, the "exact" simulated ambient values(e.g. heading, location..) will be manipulated with different phenomena like noise or an offset-value. For the reason that all components of the Cubesat will be operating in a very confined space, **micro**electromechanical ("MEMS") sensors must often be used as a replacement for state of the art instruments. As a consequence, an examination of the different distortion phenomena is essential for the mission's success.

The following instruments will be examined:
* A Gyroscope (MEMS)
* A magnetic field sensor (MEMS magnetometer)
* Horizon detector
* Star detector

To eventually legitimate the sensor-simulations, _real_ measurements of selected instruments will be acquired and compared with the simulated results.

# Gyroscope
Generally, a gyroscope is capable of measuring **angular velocities**. 

While there exists a whole bunch of different working principles, like for example [Ring laser gyroscopes](https://en.wikipedia.org/wiki/Ring_laser_gyroscope) and [Fiber optic gyroscopes](https://en.wikipedia.org/wiki/Fiber_optic_gyroscope), the use of anything but **MEMS gyroscopes** seems unreasonable due cost and the available space.

The main signal-distorting phenomena are:
* An unknown offset (affected by temperature)
* Nonlinearity (affected by temperature)
* Noise
* Cut-Off at maximum angular velocity
* Quantization (due to digital data transmission)
