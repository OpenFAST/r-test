# Run-up of an unbalanced shaft

## System description

A shaft of length L = 0.8 m is defined along the global X axis and is supported at both ends by two identical ground bushings (at x = -0.4 m and x = +0.4 m). Each bushing has the same translational stiffness and damping in x, y and z (no rotational terms). The only mass of the system is a lumped mass of 0.5 kg placed at the middle of the shaft, 0.01 m above the rotation axis (mass imbalance). The shaft itself has no mass.

The shaft is driven around the global X axis with a prescribed speed that increases linearly from 0 rpm at t = 0 s to 4000 rpm at t = 10 s. The shaft motion is constrained by the bushings. The imbalance excites the vertical (Z) and lateral (Y) directions. Gravity acts along -Z.

![Schematic representation of the system](Schematic_representation.png)

| Parameter | Value |
|---|---|
| Shaft length, L | 0.8 m |
| Unbalanced mass, m | 0.5 kg |
| Eccentricity (distance of the mass to the rotation axis), r | 0.01 m |
| Bushing stiffness (in x, y and z), k | 9E3 N/m |
| Bushing damping (in x, y and z), c | 5 N-s/m |
| Gravity, g | 9.80665 m/s^2 |
| Speed ramp | 0 to 4000 rpm in 10 s |
| Simulation length | 10 s |

## Natural frequency and damping

The two bushings act in parallel on the lumped mass: k = 2 x 9E3 = 18000 N/m and c = 2 x 5 = 10 Ns/m, with m = 0.5 kg.

- Natural frequency: f = sqrt(k/m) / (2 pi) = 30.2 Hz.
- Critical speed: 30.2 Hz · 60 = 1812 rpm.
- Damping ratio: zeta = c / (2 sqrt(k m)) = 5.3 % of critical damping.

## Mass imbalance

The mass imbalance generates a centrifugal force over the system, F = m·ω²·r, that depends on the unbalanced mass itself (m), the shaft rotation speed squared (ω^2) and the distance of the mass with regard to the rotation axis (r).

## Expected behavior

- Around 1800 rpm (t ~ 4.5 s) the system is in resonant conditions: the rotation frequency matches the natural frequency and the amplitude of the response peaks.

![Displacement of the eccentric mass in Y versus shaft speed](Displacement_vs_shaft-speed.png)

Displacement of the eccentric mass (CoG) in Y versus shaft speed. The peak amplitude is about 91 mm.

## Reference results

`ProjectChrono_reference_results.txt` contains the results of a multibody simulation of this system in Project Chrono. The columns are the shaft angle [deg] and angular velocity [deg/s], the displacement of the eccentric mass in Y and Z from its initial position [m], and the applied force from the shaft over each bushing in Y and Z [N].