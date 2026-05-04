# Physics 7B Master Formula Sheet
## Thermodynamics, Electrostatics, Circuits, Magnetism, and Induction

This file is a compact master reference built from the recurring concepts and problem structures appearing in the provided Physics 7B materials.

It is not just a list of equations. It is organized by:
- core law
- meaning
- common use case
- standard manipulations
- common traps

---

# 0. Constants, Symbols, and Conventions

## Fundamental constants

- Boltzmann constant: `k_B`
- Gas constant: `R = N_A k_B`
- Vacuum permittivity: `\epsilon_0`
- Vacuum permeability: `\mu_0`
- Coulomb constant:
  `k = 1 / (4 \pi \epsilon_0)`

## Common symbols

- `n` = number of moles
- `N` = number of particles
- `T` = temperature
- `P` = pressure
- `V` = volume
- `Q` = heat or electric charge depending on context
- `W` = work
- `U` or `E_int` = internal energy
- `S` = entropy
- `C` = capacitance or heat capacity depending on context
- `c` = specific heat
- `L` = latent heat or geometric length depending on context
- `I` = current
- `R` = resistance or radius depending on context
- `\rho` = resistivity or charge density depending on context
- `\sigma` = surface charge density
- `\lambda` = linear charge density
- `j` = current density
- `v_d` = drift velocity
- `\Phi_B` = magnetic flux
- `\mathcal{E}` = emf

## Sign conventions

### Thermodynamics
- `\Delta U = Q - W`
- `Q > 0` means heat enters the system
- `W > 0` means work done by the system on the surroundings

### Electrostatics / Circuits
- Potential difference often defined as `\Delta V = V_f - V_i`
- Potential energy change: `\Delta U_e = q \Delta V`

### Magnetism
- Use right-hand rule carefully
- For negative charges, force direction is opposite the right-hand-rule direction for positive charge

---

# 1. Thermal Expansion

## Linear expansion

\[
\Delta \ell = \alpha \ell_0 \Delta T
\]

Equivalent form:

\[
\ell = \ell_0 (1 + \alpha \Delta T)
\]

### Use
- rod length changes
- hole size changes in plates
- side-length changes of geometric objects

### Important idea
A hole in a plate expands or contracts as if it were made of the same material as the plate.

## Volume expansion

\[
\Delta V = \beta V_0 \Delta T
\]

For isotropic solids, approximately:

\[
\beta \approx 3\alpha
\]

---

# 2. Ideal Gas and Kinetic Theory

## Ideal gas law

\[
PV = Nk_B T = nRT
\]

### Standard manipulations
- solve for one variable using three others
- compare states:
\[
\frac{P_i V_i}{T_i} = \frac{P_f V_f}{T_f}
\]

## rms speed

\[
\frac{1}{2} m v_{\text{rms}}^2 = \frac{3}{2} k_B T
\]

So:

\[
v_{\text{rms}} = \sqrt{\frac{3k_B T}{m}}
\]

Hence speed scales like:

\[
v_{\text{rms}} \propto \sqrt{T}
\]

Thus:

\[
\frac{v_{\text{rms},f}}{v_{\text{rms},i}} = \sqrt{\frac{T_f}{T_i}}
\]

---

# 3. Internal Energy and Heat Capacities

## Internal energy of an ideal gas

For a gas with `d` active degrees of freedom:

\[
U = E_{\text{int}} = \frac{d}{2} N k_B T = \frac{d}{2} nRT
\]

So the change is:

\[
\Delta U = \frac{d}{2} nR \Delta T
\]

## Molar heat capacities

\[
C_V = \frac{d}{2}R
\]

\[
C_P - C_V = R
\]

\[
C_P = C_V + R
\]

## Adiabatic exponent

\[
\gamma = \frac{C_P}{C_V} = \frac{d+2}{d}
\]

### Common values
- monatomic gas in 3D: `d = 3`
  - `C_V = 3R/2`
  - `C_P = 5R/2`
  - `\gamma = 5/3`
- diatomic gas with vibrations frozen: `d = 5`
  - `C_V = 5R/2`
  - `C_P = 7R/2`
  - `\gamma = 7/5`

---

# 4. First Law of Thermodynamics

## Differential form

\[
dU = dQ - dW
\]

For quasistatic mechanical work:

\[
dW = P\,dV
\]

So:

\[
dU = dQ - P\,dV
\]

## Finite-process form

\[
\Delta U = Q - W
\]

## Work done by the gas

\[
W = \int P\,dV
\]

### Geometric meaning
On a P-V diagram, work is the signed area under the curve.

### Signs
- expansion: `dV > 0`, so usually `W > 0`
- compression: `dV < 0`, so usually `W < 0`

---

# 5. Standard Thermodynamic Processes

## Isobaric process

Pressure constant.

### Work
\[
W = P\Delta V
\]

### Heat
\[
Q = nC_P \Delta T
\]

### Internal energy
\[
\Delta U = nC_V \Delta T
\]

---

## Isochoric process

Volume constant.

### Work
\[
W = 0
\]

### Heat
\[
Q = nC_V \Delta T
\]

### Internal energy
\[
\Delta U = nC_V \Delta T
\]

---

## Isothermal process (ideal gas)

Temperature constant.

### Internal energy
\[
\Delta U = 0
\]

### Work
\[
W = nRT \ln\!\left(\frac{V_f}{V_i}\right)
\]

### Heat
\[
Q = W = nRT \ln\!\left(\frac{V_f}{V_i}\right)
\]

---

## Reversible adiabatic process

\[
Q = 0
\]

\[
\Delta U = -W
\]

### Equation of state along the path
\[
PV^\gamma = \text{const}
\]

Equivalent useful forms:
\[
TV^{\gamma - 1} = \text{const}
\]
\[
T^\gamma P^{1-\gamma} = \text{const}
\]

### Work
\[
W = \frac{P_iV_i - P_fV_f}{\gamma - 1}
\]

Equivalent form:
\[
W = \frac{nR(T_i - T_f)}{\gamma - 1}
\]

---

# 6. Entropy

## Definition for a reversible process

\[
dS = \frac{dQ_{\text{rev}}}{T}
\]

So:

\[
\Delta S = \int \frac{dQ_{\text{rev}}}{T}
\]

## State-function principle
Entropy depends only on initial and final equilibrium states, not on the actual path.

This is crucial for:
- irreversible free expansion
- sudden thermal contact problems
- non-quasistatic changes

Compute entropy change by inventing any convenient reversible path between the same endpoints.

---

## Entropy change of an ideal gas

A very useful general formula is:

\[
\Delta S = nC_V \ln\!\left(\frac{T_f}{T_i}\right) + nR \ln\!\left(\frac{V_f}{V_i}\right)
\]

Equivalent form:

\[
\Delta S = nC_P \ln\!\left(\frac{T_f}{T_i}\right) - nR \ln\!\left(\frac{P_f}{P_i}\right)
\]

## Special cases

### Reversible isothermal ideal gas
\[
\Delta S = nR \ln\!\left(\frac{V_f}{V_i}\right)
\]

### Reversible isochoric
\[
\Delta S = nC_V \ln\!\left(\frac{T_f}{T_i}\right)
\]

### Reversible isobaric
\[
\Delta S = nC_P \ln\!\left(\frac{T_f}{T_i}\right)
\]

### Reversible adiabatic
\[
\Delta S = 0
\]

---

## Entropy of heating/cooling a substance with constant specific heat

For mass `m` and specific heat `c`:

\[
\Delta S = mc \ln\!\left(\frac{T_f}{T_i}\right)
\]

For `n` moles and molar heat capacity `C`:

\[
\Delta S = nC \ln\!\left(\frac{T_f}{T_i}\right)
\]

---

## Entropy of a phase change at constant temperature

\[
\Delta S = \frac{Q_{\text{rev}}}{T} = \frac{mL}{T}
\]

Use plus sign for melting/vaporization and minus sign for freezing/condensation.

---

## Total entropy and irreversibility

\[
\Delta S_{\text{universe}} = \Delta S_{\text{system}} + \Delta S_{\text{environment}}
\]

For irreversible processes:

\[
\Delta S_{\text{universe}} > 0
\]

For reversible processes:

\[
\Delta S_{\text{universe}} = 0
\]

---

# 7. Phase Changes and Heating Curves

## Sensible heating
Temperature changes within a single phase.

\[
Q = mc\Delta T
\]

## Latent heating
Temperature stays constant during a phase change.

\[
Q = mL
\]

### Common interpretation of a temperature-time plot under constant heating/cooling power
If `dQ/dt` is constant:
- sloped segments correspond to specific heat
- flat plateaus correspond to latent heat

## Extracting specific heat from slope

If power magnitude `P_{\text{th}} = |dQ/dt|` is constant, then

\[
\frac{dQ}{dt} = mc \frac{dT}{dt}
\]

So:

\[
c = \frac{1}{m}\frac{dQ/dt}{dT/dt}
\]

Thus:
- larger slope `dT/dt` means smaller specific heat
- flatter slope means larger specific heat

## Extracting latent heat from plateau duration

At a phase transition:

\[
Q = mL
\]

If heat flow rate magnitude is constant:

\[
mL = \left|\frac{dQ}{dt}\right| \Delta t_{\text{plateau}}
\]

So:

\[
L = \frac{|dQ/dt|\,\Delta t_{\text{plateau}}}{m}
\]

---

# 8. Heat Conduction

## Fourier’s law in 1D

\[
\frac{dQ}{dt} = -kA \frac{dT}{dx}
\]

Where:
- `k` = thermal conductivity
- `A` = cross-sectional area
- `dT/dx` = temperature gradient

### Meaning of the minus sign
Heat flows from high temperature to low temperature.

## Uniform rod of length `L`

For constant `A`, steady state, and endpoint temperatures `T_H` and `T_C`:

\[
\frac{dQ}{dt} = kA \frac{T_H - T_C}{L}
\]

## Variable cross-section rod

Use differential thermal resistance:

\[
dR_{\text{th}} = \frac{dx}{kA(x)}
\]

Then integrate:

\[
R_{\text{th}} = \int \frac{dx}{kA(x)}
\]

and

\[
\frac{dQ}{dt} = \frac{\Delta T}{R_{\text{th}}}
\]

This is the standard method for conical or tapered rods.

---

# 9. Heat Engines

## Efficiency

\[
e = \frac{W_{\text{net}}}{Q_{\text{in}}}
\]

## Net work from P-V cycle
The net work over one full cycle is the area enclosed by the cycle on the P-V diagram:

\[
W_{\text{net}} = \oint P\,dV
\]

## Carnot efficiency

\[
e_{\text{Carnot}} = 1 - \frac{T_L}{T_H}
\]

Where `T_H` and `T_L` are absolute temperatures.

### Important principle
No engine operating between the same two extreme temperatures can exceed Carnot efficiency.

---

# 10. Electrostatics: Coulomb’s Law and Electric Field

## Coulomb force between point charges

\[
\vec{F} = \frac{1}{4\pi\epsilon_0} \frac{Q_1Q_2}{r^2}\,\hat{r}
\]

Magnitude:

\[
F = k \frac{|Q_1Q_2|}{r^2}
\]

## Electric field of a point charge

\[
\vec{E} = \frac{1}{4\pi\epsilon_0}\frac{Q}{r^2}\,\hat{r}
\]

## Force on a charge in a field

\[
\vec{F} = q\vec{E}
\]

### Direction rule
- for `q > 0`, force is along `\vec{E}`
- for `q < 0`, force is opposite `\vec{E}`

## Superposition
Fields and forces add vectorially:

\[
\vec{E}_{\text{net}} = \sum_i \vec{E}_i
\]

\[
\vec{F}_{\text{net}} = \sum_i \vec{F}_i
\]

---

# 11. Electric Potential

## Definition

\[
\Delta V = -\int \vec{E}\cdot d\vec{\ell}
\]

## Potential of a point charge

\[
V = \frac{1}{4\pi\epsilon_0}\frac{Q}{r}
\]

if `V(\infty)=0`.

## Superposition for potential
Potential is scalar, so it adds algebraically:

\[
V_{\text{net}} = \sum_i V_i
\]

## Potential energy

\[
U_e = qV
\]

## Change in electric potential energy

\[
\Delta U_e = q\Delta V
\]

## Energy conservation for particle motion in electrostatics

\[
K_i + U_i = K_f + U_f
\]

If released from rest:

\[
\frac{1}{2}mv_f^2 = U_i - U_f = q(V_i - V_f)
\]

Be careful with sign if `q` is negative.

---

# 12. Gauss’s Law

## Integral form

\[
\oint \vec{E}\cdot d\vec{A} = \frac{Q_{\text{enc}}}{\epsilon_0}
\]

## When to use it
Use Gauss’s law when symmetry makes `E` constant on a Gaussian surface:
- spherical symmetry
- cylindrical symmetry
- planar symmetry

## Spherical symmetry

For enclosed charge `Q_{\text{enc}}(r)`:

\[
E(4\pi r^2) = \frac{Q_{\text{enc}}(r)}{\epsilon_0}
\]

So:

\[
E(r) = \frac{1}{4\pi\epsilon_0}\frac{Q_{\text{enc}}(r)}{r^2}
\]

## Cylindrical symmetry

For a coaxial Gaussian cylinder of radius `r` and length `L`:

\[
E(2\pi rL) = \frac{Q_{\text{enc}}}{\epsilon_0}
\]

So if linear charge density is `\lambda`:

\[
E(r) = \frac{\lambda}{2\pi\epsilon_0 r}
\]

---

# 13. Conductors in Electrostatic Equilibrium

## Core facts
- electric field inside conducting material is zero:
\[
\vec{E} = 0
\]
inside the conductor
- conductor is an equipotential
- excess charge resides on surfaces
- field just outside the surface is perpendicular to the surface

## Surface field relation

\[
E_{\perp,\text{outside}} = \frac{\sigma}{\epsilon_0}
\]

for a conductor in vacuum.

## Consequences for shells
If a charge is enclosed inside a conducting shell:
- induced charge appears on the inner surface to cancel field in the conducting material
- the remainder appears on the outer surface according to the shell’s net charge

## Conducting sphere of radius `R`

### Electric field
- for `r < R`:
\[
E = 0
\]
- for `r \ge R`:
\[
E = \frac{1}{4\pi\epsilon_0}\frac{Q}{r^2}
\]

### Potential with `V(\infty)=0`
- for `r \ge R`:
\[
V(r) = \frac{1}{4\pi\epsilon_0}\frac{Q}{r}
\]
- for `r < R`:
\[
V(r) = \frac{1}{4\pi\epsilon_0}\frac{Q}{R}
\]

---

# 14. Common Symmetric Charge Distributions

## Ring of charge on its axis

For total charge `Q`, radius `R`, and axial coordinate `x`:

\[
V(x) = \frac{1}{4\pi\epsilon_0}\frac{Q}{\sqrt{x^2 + R^2}}
\]

\[
E_x(x) = \frac{1}{4\pi\epsilon_0}\frac{Qx}{(x^2 + R^2)^{3/2}}
\]

Direction is along the axis.

## Annulus on axis
Think of it as:
- large disk minus small disk
or
- sum of thin rings

## Charged rod
Usually solve by integrating:
- `dQ = \lambda\,dx`
- `dV = k\,dQ/r`
- `d\vec{E}` component-by-component

## Spherical shell
Outside behaves like a point charge at the center.
Inside the shell:
\[
E = 0
\]

## Infinite line charge

\[
E(r) = \frac{\lambda}{2\pi\epsilon_0 r}
\]

## Infinite cylinder with uniform volume charge density `\rho`

### Inside (`r < R`)
\[
Q_{\text{enc}} = \rho \pi r^2 L
\]

\[
E(2\pi rL) = \frac{\rho \pi r^2L}{\epsilon_0}
\]

So:

\[
E(r) = \frac{\rho r}{2\epsilon_0}
\]

### Outside (`r \ge R`)
\[
Q_{\text{enc}} = \rho \pi R^2L
\]

\[
E(r) = \frac{\rho R^2}{2\epsilon_0 r}
\]

---

# 15. Small-Oscillation / SHM Pattern in Electrostatics

A recurring exam structure is to show that a charge near a symmetry center undergoes SHM.

## Standard SHM equation

\[
\frac{d^2x}{dt^2} + \omega^2 x = 0
\]

## Equivalent force law

\[
F = -kx
\]

Then:

\[
m\ddot{x} = -kx
\]

so

\[
\omega = \sqrt{\frac{k}{m}}
\]

## Electrostatic version
Expand the electric field near the equilibrium point:

\[
E(x) \approx -Cx
\]

Then for a particle of charge `q`:

\[
F = qE \approx -qCx
\]

If this is restoring, then:

\[
\omega = \sqrt{\frac{qC}{m}}
\]

with sign interpreted carefully so `\omega^2 > 0`.

---

# 16. Capacitance

## Definition

\[
C = \frac{Q}{\Delta V}
\]

## Parallel-plate capacitor

\[
C = \epsilon_0 \frac{A}{d}
\]

With dielectric constant `K`:

\[
C = K\epsilon_0 \frac{A}{d}
\]

## Cylindrical capacitor

For inner radius `R_1`, outer radius `R_2`, length `L`:

\[
C = \frac{2\pi\epsilon_0 L}{\ln(R_2/R_1)}
\]

Capacitance per unit length:

\[
\frac{C}{L} = \frac{2\pi\epsilon_0}{\ln(R_2/R_1)}
\]

## Spherical capacitor

For radii `a < b`:

\[
C = 4\pi\epsilon_0 \frac{ab}{b-a}
\]

---

# 17. Capacitors in Series and Parallel

## Parallel

\[
C_{\text{eq}} = C_1 + C_2 + \cdots
\]

Same voltage across each branch.

## Series

\[
\frac{1}{C_{\text{eq}}} = \frac{1}{C_1} + \frac{1}{C_2} + \cdots
\]

Same charge magnitude on each capacitor.

---

# 18. Energy Stored in a Capacitor

\[
U_C = \frac{1}{2}CV^2 = \frac{Q^2}{2C} = \frac{1}{2}QV
\]

Use whichever form matches the known quantities.

---

# 19. Dielectrics

## Capacitance with dielectric

\[
C = K C_0
\]

where `C_0` is the vacuum capacitance.

## Physical interpretation
The dielectric polarizes, producing an induced field opposing the original field.

Thus, for fixed free charge:
- electric field decreases
- voltage decreases
- capacitance increases

### Two common situations

#### Battery disconnected
Charge `Q` fixed.
If dielectric inserted:
- `C` increases
- `V = Q/C` decreases

#### Battery connected
Voltage `V` fixed.
If dielectric inserted:
- `C` increases
- charge drawn from battery increases

## Composite dielectric capacitors
Treat as combinations of capacitors:
- same `V` across side-by-side regions -> parallel
- same `Q` through stacked regions -> series

---

# 20. Current, Current Density, and Drift Velocity

## Current

\[
I = \frac{dQ}{dt}
\]

## Microscopic current relation

\[
I = nqAv_d
\]

Where:
- `n` = number density of carriers
- `q` = carrier charge magnitude
- `A` = cross-sectional area
- `v_d` = drift speed

Some courses use `d` for atomic or carrier density; adapt notation carefully.

## Current density

\[
j = \frac{I}{A}
\]

Also:

\[
j = nqv_d
\]

So:

\[
v_d = \frac{j}{nq}
\]

or

\[
v_d = \frac{I}{nqA}
\]

---

# 21. Resistance and Resistivity

## Uniform conductor

\[
R = \rho \frac{L}{A}
\]

where:
- `\rho` = resistivity
- `L` = length
- `A` = cross-sectional area

## Differential form for varying area

\[
dR = \rho \frac{dx}{A(x)}
\]

Then integrate:

\[
R = \int \rho \frac{dx}{A(x)}
\]

This is the standard method for cones, truncated pyramids, tapered wires, and nonuniform bars.

## If total current is constant
Then inside a varying-area conductor:

\[
j(x) = \frac{I}{A(x)}
\]

and

\[
v_d(x) = \frac{I}{nqA(x)}
\]

---

# 22. RC Circuits

## Time constant

\[
\tau = RC
\]

Use equivalent `R_{\text{eq}}` and `C_{\text{eq}}` if the circuit reduces to a simpler RC form.

## Charging capacitor

### Charge
\[
Q(t) = CE\left(1 - e^{-t/RC}\right)
\]

### Capacitor voltage
\[
V_C(t) = E\left(1 - e^{-t/RC}\right)
\]

### Resistor voltage
\[
V_R(t) = E e^{-t/RC}
\]

### Current
\[
I(t) = \frac{E}{R}e^{-t/RC}
\]

## Useful inversion
If
\[
V_R(t) = E e^{-t/\tau}
\]
and you want the time when `V_R = \alpha E`, then

\[
\alpha = e^{-t/\tau}
\]

so

\[
t = -\tau \ln \alpha
\]

Example:
If `V_R = E/5`, then

\[
t = \tau \ln 5
\]

---

# 23. Magnetism: Magnetic Force on Charges

## Lorentz force (magnetic part)

\[
\vec{F}_B = q \vec{v} \times \vec{B}
\]

Magnitude:

\[
F_B = |q|vB\sin\theta
\]

where `\theta` is the angle between `\vec{v}` and `\vec{B}`.

## Key facts
- magnetic force is perpendicular to velocity
- magnetic force does no work
- speed remains constant in a purely magnetic field

\[
W_B = 0
\]

So kinetic energy and speed stay constant.

---

# 24. Charged Particle Motion in a Uniform Magnetic Field

## Pure perpendicular entry
If `\vec{v} \perp \vec{B}`, the particle moves in a circle.

Magnetic force provides centripetal force:

\[
|q|vB = \frac{mv^2}{r}
\]

So:

\[
r = \frac{mv}{|q|B}
\]

Angular speed:

\[
\omega_c = \frac{|q|B}{m}
\]

Period:

\[
T = \frac{2\pi m}{|q|B}
\]

## General angled entry
Decompose velocity:
- parallel component:
\[
v_\parallel = v\cos\theta
\]
- perpendicular component:
\[
v_\perp = v\sin\theta
\]

Then motion is helical:
- circular motion from `v_\perp`
- uniform motion along field from `v_\parallel`

### Radius of helix
\[
r = \frac{mv_\perp}{|q|B}
\]

### Pitch
distance advanced along field in one full turn:

\[
p = v_\parallel T = v_\parallel \frac{2\pi m}{|q|B}
\]

So:

\[
p = \frac{2\pi m v\cos\theta}{|q|B}
\]

## Speed in a magnetic field
Since magnetic force does no work:

\[
v_f = v_i
\]

even after traveling any distance along the field.

---

# 25. Magnetic Field from Currents

## Biot-Savart law

\[
d\vec{B} = \frac{\mu_0}{4\pi} \frac{I\,d\vec{\ell}\times \hat{r}}{r^2}
\]

Use for:
- finite wires
- arcs
- composite shapes

## Long straight wire

\[
B = \frac{\mu_0 I}{2\pi r}
\]

Direction from right-hand rule.

## Circular arc of radius `R` and angle `\phi` in radians

At the center:

\[
B = \frac{\mu_0 I \phi}{4\pi R}
\]

Special cases:
- full circle `\phi = 2\pi`:
\[
B = \frac{\mu_0 I}{2R}
\]
- semicircle `\phi = \pi`:
\[
B = \frac{\mu_0 I}{4R}
\]
- quarter circle `\phi = \pi/2`:
\[
B = \frac{\mu_0 I}{8R}
\]

## Straight radial segment through the center line
If `d\vec{\ell}` is parallel to `\hat{r}`, then:

\[
d\vec{\ell}\times \hat{r} = 0
\]

so such a segment contributes zero field at the center.

This is a common shortcut in arc-plus-line problems.

---

# 26. Ampère’s Law

## Integral form

\[
\oint \vec{B}\cdot d\vec{\ell} = \mu_0 I_{\text{enc}}
\]

Use when there is high symmetry:
- infinite straight wire
- infinite cylindrical current distributions
- solenoids, toroids in later courses

## Solid cylindrical wire of radius `a` with uniform current density

Total current:

\[
I = j \pi a^2
\]

### Inside (`r < a`)
Enclosed current:

\[
I_{\text{enc}} = j\pi r^2 = I\frac{r^2}{a^2}
\]

Ampère gives:

\[
B(2\pi r) = \mu_0 I_{\text{enc}}
\]

So:

\[
B(r) = \frac{\mu_0 I r}{2\pi a^2}
\]

Direction is azimuthal by right-hand rule.

### Outside (`r \ge a`)
\[
B(r) = \frac{\mu_0 I}{2\pi r}
\]

---

# 27. Magnetic Dipole Moment and Torque

## Magnetic dipole moment of a current loop

\[
\vec{\mu} = NI A\,\hat{n}
\]

Magnitude:

\[
\mu = NIA
\]

For a circular loop of radius `R`:

\[
A = \pi R^2
\]

So:

\[
\mu = NI\pi R^2
\]

Direction from right-hand rule:
curl fingers with current, thumb gives `\vec{\mu}`.

## Torque in a uniform magnetic field

\[
\vec{\tau} = \vec{\mu} \times \vec{B}
\]

Magnitude:

\[
\tau = \mu B \sin\theta
\]

where `\theta` is the angle between `\vec{\mu}` and `\vec{B}`.

## Potential energy of a magnetic dipole

\[
U = -\vec{\mu}\cdot\vec{B} = -\mu B\cos\theta
\]

## Equilibrium
- stable equilibrium when `\vec{\mu}` aligned with `\vec{B}`:
  \[
  \theta = 0
  \]
- unstable equilibrium when anti-aligned:
  \[
  \theta = \pi
  \]

---

# 28. Magnetic Flux and Faraday’s Law

## Magnetic flux

\[
\Phi_B = \int \vec{B}\cdot d\vec{A}
\]

For uniform `B` over a flat area:

\[
\Phi_B = BA\cos\theta
\]

where `\theta` is angle between `\vec{B}` and area normal.

## Faraday’s law

\[
\mathcal{E} = -\frac{d\Phi_B}{dt}
\]

For `N` turns:

\[
\mathcal{E} = -N\frac{d\Phi_B}{dt}
\]

Magnitude:

\[
|\mathcal{E}| = \left|\frac{d\Phi_B}{dt}\right|
\]

---

# 29. Lenz’s Law

The induced current flows in the direction that opposes the change in magnetic flux through the loop.

## Practical rule
1. Determine whether the external flux is increasing or decreasing.
2. Determine what magnetic field the loop would create to oppose that change.
3. Use the right-hand rule to get the induced current direction.

---

# 30. Induced Current

Once emf magnitude is known:

\[
I_{\text{ind}} = \frac{|\mathcal{E}|}{R}
\]

where `R` is the loop resistance.

## Moving-loop approximation used in these problems
If the magnetic field is approximately uniform over the loop area:

\[
\Phi_B(t) \approx B(r(t)) A
\]

So:

\[
|\mathcal{E}(t)| = A \left|\frac{dB}{dt}\right|
\]

If motion is horizontal with speed `v_0` and distance to source changes as `r(t)`:

\[
\frac{dB}{dt} = \frac{dB}{dr}\frac{dr}{dt}
\]

Then:

\[
|\mathcal{E}(t)| = A \left|\frac{dB}{dr}\right|\,|v_0|
\]

This is the standard structure for loops moving toward or away from a long wire.

---

# 31. Composite Problem Templates

## Template A: Energy from electric potential
1. Compute `V` at initial and final points
2. Compute `\Delta U_e = q(V_f - V_i)`
3. Use energy conservation to get speed

## Template B: Gauss-law field
1. Identify symmetry
2. Choose Gaussian surface
3. Compute enclosed charge
4. Solve for `E`

## Template C: Resistance of nonuniform object
1. Slice into `dx`
2. Write `dR = \rho dx / A(x)`
3. Integrate over length

## Template D: Entropy of an irreversible process
1. Ignore actual path for entropy
2. Choose a reversible path between same endpoints
3. Use ideal-gas entropy formulas or heat-capacity formulas

## Template E: Magnetic center field from composite wire
1. Break geometry into arcs + straight segments
2. Radial straight segments through center often give zero
3. Sum signed `B_z` contributions

## Template F: Induction from moving loop
1. Get `B(r)`
2. Write `\Phi_B = BA`
3. Differentiate with respect to time
4. Use Lenz’s law for current direction
5. Divide by loop resistance for current magnitude

---

# 32. Useful Geometry and Math Identities

## Log identities
\[
\ln\left(\frac{a}{b}\right) = \ln a - \ln b
\]

\[
\ln(a^n) = n\ln a
\]

## Small-angle approximations
\[
\sin x \approx x
\]

\[
\cos x \approx 1 - \frac{x^2}{2}
\]

for `|x| \ll 1`.

## Exponential approximation
\[
e^x \approx 1 + x + \frac{x^2}{2}
\]

## Binomial approximation
\[
(1+x)^\alpha \approx 1 + \alpha x + \frac{\alpha(\alpha-1)}{2}x^2
\]

for `|x| \ll 1`.

## Log approximation
\[
\ln(1+x) \approx x - \frac{x^2}{2}
\]

for `|x| \ll 1`.

## Trig identities
\[
\sin(2x) = 2\sin x \cos x
\]

\[
\cos(2x) = 2\cos^2 x - 1
\]

\[
\sin(a+b) = \sin a \cos b + \cos a \sin b
\]

\[
\cos(a+b) = \cos a \cos b - \sin a \sin b
\]

\[
1+\tan^2 x = \sec^2 x
\]

\[
1+\cot^2 x = \csc^2 x
\]

---

# 33. Common Conceptual Traps

## Thermodynamics
- Do not confuse `Q` with `\Delta U`
- In adiabatic processes, `Q = 0` does not mean temperature is constant
- Entropy can increase even when total heat exchanged by system is zero
- Entropy is a state function; heat is not

## Electrostatics
- Potential is scalar, field is vector
- Inside a conductor: `E = 0`, but potential is not necessarily zero
- A shell can have zero field inside the conducting material while still carrying nonzero surface charge
- For negative charges, force direction is opposite the electric field direction

## Circuits
- Same current in series, same voltage in parallel
- For RC charging, resistor voltage decays while capacitor voltage rises
- Use equivalent circuits carefully before applying `\tau = RC`

## Magnetism
- Magnetic force changes direction of velocity, not speed
- Always separate `v_\parallel` and `v_\perp`
- Straight segments aimed directly at the observation center often produce zero field there
- Use Lenz’s law to oppose flux change, not the flux itself

---

# 34. Fast Exam-Ready Summary

## Thermo
\[
PV = nRT
\]

\[
\Delta U = nC_V\Delta T
\]

\[
\Delta U = Q - W
\]

\[
W = \int P\,dV
\]

\[
PV^\gamma = \text{const}
\]

\[
\Delta S = nC_V\ln\!\frac{T_f}{T_i} + nR\ln\!\frac{V_f}{V_i}
\]

\[
e = \frac{W_{\text{net}}}{Q_{\text{in}}}
\]

\[
e_{\text{Carnot}} = 1 - \frac{T_L}{T_H}
\]

## Heat / phase change
\[
Q = mc\Delta T
\]

\[
Q = mL
\]

\[
\frac{dQ}{dt} = -kA\frac{dT}{dx}
\]

## Electrostatics
\[
\vec{F} = q\vec{E}
\]

\[
\vec{E}_{\text{point}} = \frac{1}{4\pi\epsilon_0}\frac{Q}{r^2}\hat{r}
\]

\[
V_{\text{point}} = \frac{1}{4\pi\epsilon_0}\frac{Q}{r}
\]

\[
\oint \vec{E}\cdot d\vec{A} = \frac{Q_{\text{enc}}}{\epsilon_0}
\]

\[
\Delta U_e = q\Delta V
\]

## Capacitors / circuits
\[
C = \frac{Q}{\Delta V}
\]

\[
C_{\parallel} = \sum C_i
\]

\[
\frac{1}{C_{\text{series}}} = \sum \frac{1}{C_i}
\]

\[
R = \rho \frac{L}{A}
\]

\[
dR = \rho \frac{dx}{A(x)}
\]

\[
\tau = RC
\]

\[
V_R(t) = E e^{-t/RC}
\]

\[
V_C(t) = E(1-e^{-t/RC})
\]

## Magnetism
\[
\vec{F}_B = q\vec{v}\times\vec{B}
\]

\[
r = \frac{mv_\perp}{|q|B}
\]

\[
T = \frac{2\pi m}{|q|B}
\]

\[
B_{\text{wire}} = \frac{\mu_0 I}{2\pi r}
\]

\[
B_{\text{arc}} = \frac{\mu_0 I\phi}{4\pi R}
\]

\[
\oint \vec{B}\cdot d\vec{\ell} = \mu_0 I_{\text{enc}}
\]

\[
\vec{\mu} = NI A \hat{n}
\]

\[
\vec{\tau} = \vec{\mu}\times\vec{B}
\]

\[
\mathcal{E} = -\frac{d\Phi_B}{dt}
\]

\[
I_{\text{ind}} = \frac{|\mathcal{E}|}{R}
\]

---

# 35. Suggested Future Additions

As more course documents arrive, add sections for:
- exact instructor conventions
- official equation-sheet notation
- recurring approximation schemes
- canonical solved geometries
- past-exam pattern summaries
- common derivation templates
- “if you see this, do this” problem maps

---