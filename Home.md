# Functions:
 
## gravityEarth(r, m)
```matlab
function F_G = gravityEarth(r, m)
```
**Parameters:**

|Name | Datatype | Description|
|---|---|---|
| `r` | Vector | Vector pointing from the earth’s center to the location of the object.|
| `m` |Int | Mass of the object |
 
**Return:**

|Name | Datatype | Description|
|---|---|---|
| `F_G` | Vector | The force acting on the object by the gravitation of the earth.|

Formular:
`F = G * m * m_Earth / r^2`

Reference: https://en.wikipedia.org/wiki/Newton%27s_law_of_universal_gravitation#Modern_form



## mFluxDesity(r, m)
```matlab
function B = mFluxDesity(r, m)
```

**Parameters:**

|Name | Datatype | Description|
|---|---|---|
| `r` | Vector | Vector pointing from the earth’s center to the location.|
| `m` |Vector | Magnetic dipole momentum of the magnet causing the magnetic field |
 
**Return:**

|Name | Datatype | Description|
|---|---|---|
| `B` | Vector | The flux-density at the location caused by the magnet.|

Formular:
`B = mu_0 / (2 * PI) * ( 3 * r * (m * r) / |r|^5 - m / |r|^3 )`

Reference: https://en.wikipedia.org/wiki/Magnetic_moment#External_magnetic_field_produced_by_a_magnetic_dipole_moment

## magneticForces(r, m, mE)
```matlab
function F_m = magneticForces(r, m, mE)
```

**Parameters:**

|Name | Datatype | Description|
|---|---|---|
| `r` | Vector | Vector pointing from the earth’s center to the location of the magnet.|
| `m` | Vector | Magnetic dipole momentum of the magnet which is watched. |
| `mE` | Vector | Magnetic dipole momentum of the earth. |
 
**Return:**

|Name | Datatype | Description|
|---|---|---|
| `F_m` | Vector | The force acting on the center of the magnet by the magnetic force of the earth.|

Formular:
``` 
rh = r / norm(r);
F_m = 3 * MU_0 /( 4* pi * (norm(r)^4)) * ( m * dot(mE, rh) + mE * dot(m,r) + rh * dot(m, mE) - 5 * rh * dot(mE, rh) * dot(m, rh))
```

Reference: https://en.wikipedia.org/wiki/Magnetic_moment#Forces_between_two_magnetic_dipoles
 
 
 
 ## magneticTorque(B, m)
```matlab
function t = magneticTorque(B, m)
```

**Parameters:**

|Name | Datatype | Description|
|---|---|---|
| `B` | Vector | Magnetic flux desitiy at the location of the object.|
| `m` | Vector | Magnetic dipole moment of the magent. |
 
**Return:**

|Name | Datatype | Description|
|---|---|---|
| `t` | Vector | The torque acting on the the magnet by the magnetic field of the earth.|
 

Formular:
`t = m x B`

Reference: https://en.wikipedia.org/wiki/Magnetic_moment#Forces_between_two_magnetic_dipoles
 
 ## rotateVec(k, v, theta)
```matlab
function vRot = rotateVec(k, v, theta)
```

**Parameters:**

|Name | Datatype | Description|
|---|---|---|
| `k` | Unit Vector | Unit Vector describing the rotation axis.|
| `v` | Vector | Vector to be rotated around `k`. |
| `theta` | Double| Rotation angle in radiands. |
 
**Return:**

|Name | Datatype | Description|
|---|---|---|
| `vRot ` | Vector | The rotated Vector.|
 

Formular:
`vRot = v * cos(theta) + cross(k,v) * sin(theta) + k * dot(k,v) * (1 - cos(theta))`

Reference: https://en.wikipedia.org/wiki/Rodrigues%27_rotation_formula

    
 
 
# Specific Constants
 
Earth Magnetic Dipole Moment:
	
	|mEarth| ≈ 10^23  A*m²



http://rogerdudler.github.io/git-guide/