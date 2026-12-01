
# Custom Scripts

Users can run BEMT simulations by writing Python scripts. The usual procedure is:

1. Define the propeller geometry and airfoil polars.
2. Specify the operating conditions and solver settings.
3. Solve the propeller performance at one operating point, or generate a performance map.
4. Extract thrust, torque, power, and, if required, the induced velocity field.

The example below follows [`[tests/x57/test_x57_prop.py](https://github.com/jeromevandenberghe/BEMT/blob/main/tests/x57/test_x57_prop.py)`](https://github.com/jeromevandenberghe/BEMT/blob/main/tests/x57/test_x57_prop.py). Its geometry and MH114 polar files are included in the repository.

## Defining the propeller geometry

The high-lift propeller is defined using its blade hub and tip radii, chord distribution, and twist distribution:

```python
from pathlib import Path
import numpy as np
import bemt
from load_polars import load_polars

thisdir = Path(__file__).resolve().parent

n_blades = 5
R_tip = 0.576 / 2.0
R_hub = 0.1168 / 2.0
n_elements = 200
collective_pitch = 0.0

blade_data = np.loadtxt(thisdir / 'Geometry' / 'blade_geometry.txt', skiprows=1)
radius_vect = blade_data[:, 0] * R_tip
chords_vect = blade_data[:, 1]
twists_vect = np.deg2rad(blade_data[:, 2])

r, chord, twist = bemt.generate_bemt_mesh(radius_vect, chords_vect, twists_vect, n_elements=n_elements)
```

The geometry file contains the radial blade stations, chord lengths, and twist angles. `generate_bemt_mesh` interpolates these distributions onto `n_elements` radial stations. The supplied angles are converted to radians.

## Defining the airfoil polars

BEMT requires lift and drag coefficient tables as functions of Reynolds number and angle of attack. For the X-57 example, the MH114 polars are loaded from `Polars/`:

```python
Re_vect, aoa_vect, cl_matrix, cd_matrix = load_polars(thisdir / 'Polars')
```

`load_polars.py` is a helper file provided alongside the test script, not a function of the `bemt` package. For a different propeller, provide your own polar tables in the same configuration format.

## Configuring a simulation

Define the freestream and rotation conditions. Angles are expressed in radians and `Omega` in rad/s:

```python
vinf = 29.838
omega = 4550.0 * 2.0 * np.pi / 60.0
alpha = 0.0  # degrees

pycfg = {
    'geometry': {
        'radius_vect': r.tolist(), 'chords_vect': chord.tolist(), 'twists_vect': twist.tolist(),
        'radius_hub': R_hub, 'radius_tip': R_tip, 'collective_pitch': collective_pitch,
        'n_elements': n_elements, 'n_blades': n_blades, 'airfoil_thickness_ratio': 0.1302,
    },
    'performance_map': {
        'vinf_vect': [vinf], 'Omega_vect': [omega],
        'collective_pitch_vect': [collective_pitch], 'altitude_vect': [0.0],
    },
    'wake': {'method': 'ConwayBemt'},
    'polars': {
        'Re_vect': Re_vect.tolist(), 'alpha_vect': aoa_vect.tolist(),
        'cl_matrix': cl_matrix.tolist(), 'cd_matrix': cd_matrix.tolist(),
    },
    'freestream': {'vinf': vinf, 'altitude': 0.0, 'Omega': omega, 'aoa': np.deg2rad(alpha)},
    'solver': {'max_iter': 1000, 'tol': 1e-6},
}
```

The `geometry`, `polars`, `freestream`, and `solver` entries define the propeller calculation. The `wake` entry selects the induced velocity model: `ConwayBemt` or `ConwayJohnson`. The `performance_map` entry is used only when generating a performance map.

## Solving one operating point

The dictionary is converted to the C++ configuration, then passed to the solver:

```python
cfg = bemt.parse_config(pycfg)
driver = bemt.Driver(cfg)
driver.run()
```

The integral results can be accessed using:

```python
T = driver.get_thrust()  # N
Q = driver.get_torque()  # N m
P = driver.get_power()   # W
eta = T * vinf / P

print('Thrust =', T, 'N')
print('Torque =', Q, 'N m')
print('Power =', P, 'W')
print('Efficiency =', eta)
```

The blade element distributions are also accessible through `driver.get_dT()` and `driver.get_dC()`; the local flow and airfoil quantities are available through `get_va3()`, `get_cl()`, `get_cd()`, `get_alpha()`, and `get_Re()`.

## Computing the propeller induced velocity field

After solving the operating point, the wake model can be evaluated at specified coordinates. In the X-57 example, an axial-radial sampling plane is constructed as follows:

```python
nx, nr = 150, 100
x_vect = np.linspace(-R_tip, 5.0 * R_tip, nx)
r_vect = np.linspace(0.0, 1.5 * R_tip, nr)
X, R = np.meshgrid(x_vect, r_vect)
coordinates = np.column_stack((X.ravel(), R.ravel(), np.zeros(X.size)))

wake = driver.compute_wake(coordinates.ravel().tolist())
va = np.asarray(wake.get_axial_velocity()).reshape(X.shape)
vr = np.asarray(wake.get_radial_velocity()).reshape(X.shape)
vu = np.asarray(wake.get_tangential_velocity()).reshape(X.shape)
```

`compute_wake` accepts a flat list of coordinates in groups of three. It returns axial, radial, and tangential induced velocity components at the requested points. The selected model is controlled by `pycfg['wake']['method']`.

## Generating a performance map

To evaluate the propeller over multiple operating conditions, set vectors of freestream velocities, rotational speeds, collective pitches, and altitudes in the `performance_map` configuration. For example, replace the previous map configuration with:

```python
pycfg['performance_map'] = {
    'vinf_vect': [20.0, 25.0, 30.0],
    'Omega_vect': [4000.0 * 2.0 * np.pi / 60.0, 4550.0 * 2.0 * np.pi / 60.0],
    'collective_pitch_vect': [0.0],
    'altitude_vect': [0.0],
}
```

Create a driver from the updated configuration and use `run_performance_map()` instead of `run()`:

```python
cfg = bemt.parse_config(pycfg)
driver = bemt.Driver(cfg)
driver.run_performance_map()
```

The performance map results are returned as parallel arrays:

```python
map_vinf = np.asarray(driver.get_map_vinf())
map_omega = np.asarray(driver.get_map_Omega())
map_pitch = np.asarray(driver.get_map_collective_pitch())
map_altitude = np.asarray(driver.get_map_altitude())

map_thrust = np.asarray(driver.get_map_thrust())
map_torque = np.asarray(driver.get_map_torque())
map_power = np.asarray(driver.get_map_power())
map_J = np.asarray(driver.get_map_J())
map_CT = np.asarray(driver.get_map_CT())
map_CP = np.asarray(driver.get_map_CP())
map_efficiency = np.asarray(driver.get_map_efficiency())
```

Each index corresponds to one operating point retained by the solver. The code iterates through all combinations of the four supplied parameter vectors, but skips invalid operating points and solutions that do not pass its physical and numerical checks. **Therefore, do not assume that the returned arrays form a complete rectangular grid.** Use the returned `get_map_*` input arrays to identify each result.

For example, plot efficiency against advance ratio:

```python
import matplotlib.pyplot as plt

plt.scatter(map_J, map_efficiency)
plt.xlabel('Advance ratio, J')
plt.ylabel('Propulsive efficiency')
plt.show()
```