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
| `F_m` | Vector | The force acting on the center of the magnet by the magnetic force of the earth.|
 
 
 
 
 
 
 
 
# Specific Constants
 
Earth Magnetic Dipole Moment:
	
	|mEarth| ≈ 10^23  A*m²



http://rogerdudler.github.io/git-guide/