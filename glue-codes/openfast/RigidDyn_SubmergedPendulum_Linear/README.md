## RigidDyn_SubmergedPendulum_Linear

Coupled linearization of RigidDyn with SeaState and HydroDyn (Morison members), checked against analytic results.

**Setup.** A double pendulum of two rods (2 m, 150 kg, 0.2 m diameter each) on revolute joints about the global y axis.
It hangs at rest from a pivot 10 m below the free surface in still water (WaveMod = 0). Each rod couples to HydroDyn
through port points at the ends of its Morison member. The two members are split by a 0.02 m gap at the hinge, so every
Morison node maps to one rod. Drag and axial coefficients are off, so the linear model has buoyancy (destabilizing for
a hanging rod) and transverse added mass (Ca = 1) only.

**Physical modes** (θ1, θ2 = absolute tilt of the upper and lower rod):

| Mode | ω (rad/s) | f (Hz) | Shape θ1 : θ2 | Description |
|---|---|---|---|---|
| 1 | 1.1982 | 0.1907 | +0.69 : +1 | In-phase swing |
| 2 | 3.2042 | 0.5100 | −0.48 : +1 | Out-of-phase (scissor) |

The analytic values are 1.1993 and 3.2160 rad/s (0.09 % and 0.37 %). The remainder is HydroDyn's discretization with
0.5 m elements. For scale, the same rods in air give 1.894 and 5.070 rad/s. On their own, buoyancy lowers both
frequencies by about 24 % and added mass by about 16 %. Damping is zero to numerical precision: no drag, and Morison members do not radiate.

**Constraint modes.** RigidDyn uses maximal coordinates: 12 states per body, 24 here. Each of the 10 constraint rows
(5 per revolute) adds a pair of non-physical eigenvalues from the Baumgarte stabilization of the constraints. They are
real, critically damped (damping ratio ≈ 1) and clustered at s ≈ −c_B/DT = −5 rad/s (about 0.80 Hz). Here c_B = 0.05
is RigidDyn's internal Baumgarte constant for tight coupling (not a user input), and DT = 0.01 s is the glue time
step: the Baumgarte gains are α = β = c_B/DT. With loose coupling (ModCoupling = 1) RigidDyn turns Baumgarte off
(c_B = 0), and these modes move to the origin.
Their location depends on DT, not on the physics or on the coupled modules: loads from other modules never excite
constraint violation, so these modes stay exactly decoupled from the physical ones.
