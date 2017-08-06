Since the Cubesat's dynamics simulation is required to represent the real circumstances as precise as possible, also the characteristics of various onboard-instruments need to be taken into account when it comes to attitude determination.

To imitate the sensor readings in space, the "exact" simulated ambient values(e.g. heading, location..) will be manipulated with different phenomena like noise or an offset-value. For the reason that all components of the Cubesat will be operating in a very confined space, **micro**electromechanical ("MEMS") sensors must often be used as a replacement for state of the art instruments. As a consequence, an examination of the different distortion phenomena is essential for the mission's success.

The following instruments will be examined:
* A MEMS Gyroscope
* A MEMS magnetic field sensor (magnetometer)
* Horizon detector
* Star detector

To eventually legitimate the sensor-simulations, _real_ measurements of selected instruments will be acquired and compared with the simulated results.