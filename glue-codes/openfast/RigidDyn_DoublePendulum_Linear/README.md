## RigidDyn_DoublePendulum_Linear

Linearization of a RigidDyn-only model (no other modules), checked against analytic results.

**Setup.** A compound double pendulum: two uniform rods (1 m, 1 kg each) on revolute joints about the global y axis,
hanging at rest under gravity. Linearized at t = 0.

**Physical modes** (θ1, θ2 = absolute tilt of the upper and lower rod):

| Mode | ω (rad/s) | f (Hz) | Shape θ1 : θ2 | Description |
|---|---|---|---|---|
| 1 | 2.6785 | 0.4263 | +0.70 : +1 | In-phase swing |
| 2 | 7.1600 | 1.1395 | −0.48 : +1 | Out-of-phase (scissor) |

These match the analytic small-oscillation frequencies to about 1.5e-5. The remainder is the
central-difference error of RigidDyn's state Jacobians. Their damping is zero to numerical precision.

**Constraint modes.** RigidDyn uses maximal coordinates: 12 states per body, 24 here. Each of the 10 constraint rows
(5 per revolute) adds a pair of non-physical eigenvalues from the Baumgarte stabilization of the constraints. They are
real, critically damped (damping ratio ≈ 1) and clustered at s ≈ −c_B/DT = −5 rad/s (about 0.80 Hz). Here c_B = 0.05
is RigidDyn's internal Baumgarte constant for tight coupling (not a user input), and DT = 0.01 s is the glue time
step: the Baumgarte gains are α = β = c_B/DT. With loose coupling (ModCoupling = 1) RigidDyn turns Baumgarte off
(c_B = 0), and these modes move to the origin.
Their location depends on DT, not on the physics. They are exactly decoupled from the physical modes: the physical
eigenvalues do not depend on them.
