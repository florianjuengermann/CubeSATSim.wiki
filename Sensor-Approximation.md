# Overview
Since the Cubesat's dynamics simulation is required to represent the real circumstances as precise as possible, also the characteristics of various onboard-instruments need to be taken into account when it comes to attitude determination.

To imitate the sensor readings in space, the "exact" simulated ambient values(e.g. heading, location..) will be manipulated with different phenomena like noise or an offset-value. For the reason that all components of the Cubesat will be operating in a very confined space, **micro**electromechanical ("MEMS") sensors must often be used as a replacement for state of the art instruments. As a consequence, an examination of the different distortion phenomena is essential for the mission's success.

The following instruments will be examined:
* A Gyroscope (MEMS)
* A magnetic field sensor (MEMS magnetometer)
* Horizon detector
* Star detector

To eventually legitimate the sensor-simulations, _real_ measurements of selected instruments will be acquired and compared with the simulated results.

The main signal-distorting phenomena affecting most sensors are:
* An unknown offset (often affected by temperature)
* Nonlinearity (often affected by temperature)
* Noise
* Maximum output value range
* Quantization (due to digital data transmission)


# Gyroscope
Generally, a gyroscope is capable of measuring **angular velocities**. 

While there exists a whole bunch of different working principles, like for example [Ring laser gyroscopes](https://en.wikipedia.org/wiki/Ring_laser_gyroscope) and [Fiber optic gyroscopes](https://en.wikipedia.org/wiki/Fiber_optic_gyroscope), the use of anything but **MEMS gyroscopes** seems unreasonable due cost and the available space.

One of it's main disadvantages is the unknown offset. it might be quite small, but integrating the sensor output over time to retrieve _absolute_ angles is not advisable due to the resulting integration error.
A solution would be to retrieve the offset by calibration:
First, collect n data samples at a known angular velocity. Then calculate the mean of the n data samples and subtract the known angular velocity. The result will be an approximation of the offset (if n converges against infinity, it will become more precise due to the lower impact of noise).
However, an additional sensor(e.g. star sensor) must be available to measure the angular velocity during the calibration.
In this case, a fusion of both sensor readings could potentially result in more accurate results.


# Magnetic field sensor
A magnetic field sensor is basically a device that is able to characterize the ambient magnetic field's flux density described by a specific direction and magnitude. Whereas the direction can be given in any format, the magnitude is most commonly measured in the _derived_ SI unit [teslas](https://en.wikipedia.org/wiki/Tesla_(unit)).