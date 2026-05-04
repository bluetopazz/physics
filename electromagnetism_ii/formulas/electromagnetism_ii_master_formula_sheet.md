# Electromagnetism II — Master Formula Sheet
## Griffiths Chapters 8–11
## PUC-Rio FIS-1302

---

# 0. Constants, conventions, and vector identities

## Fundamental constants

- Speed of light in vacuum:
  \[
  c = \frac{1}{\sqrt{\mu_0 \epsilon_0}}
  \]

- Vacuum permittivity:
  \[
  \epsilon_0
  \]

- Vacuum permeability:
  \[
  \mu_0
  \]

---

## Complex time dependence convention

For time-harmonic fields, it is often convenient to use:

\[
\mathbf{E}(\mathbf{r},t) = \Re\left[\mathbf{E}_0(\mathbf{r}) e^{-i\omega t}\right]
\]

and similarly for \(\mathbf{B}, \mathbf{D}, \mathbf{H}\).

Be consistent with the sign convention for \(e^{-i\omega t}\) or \(e^{+i\omega t}\).

---

## Common vector identities

\[
\nabla \cdot (\nabla \times \mathbf{A}) = 0
\]

\[
\nabla \times (\nabla \phi) = 0
\]

\[
\nabla \times (\nabla \times \mathbf{A})
= \nabla(\nabla \cdot \mathbf{A}) - \nabla^2 \mathbf{A}
\]

\[
\nabla \cdot (\phi \mathbf{A}) = \phi (\nabla \cdot \mathbf{A}) + \mathbf{A}\cdot \nabla \phi
\]

\[
\nabla \cdot (\mathbf{A}\times \mathbf{B})
= \mathbf{B}\cdot (\nabla \times \mathbf{A}) - \mathbf{A}\cdot (\nabla \times \mathbf{B})
\]

---

# 1. Maxwell’s equations

## Differential form

\[
\nabla \cdot \mathbf{E} = \frac{\rho}{\epsilon_0}
\]

\[
\nabla \cdot \mathbf{B} = 0
\]

\[
\nabla \times \mathbf{E} = -\frac{\partial \mathbf{B}}{\partial t}
\]

\[
\nabla \times \mathbf{B}
= \mu_0 \mathbf{J} + \mu_0 \epsilon_0 \frac{\partial \mathbf{E}}{\partial t}
\]

---

## Integral form

\[
\oint_S \mathbf{E}\cdot d\mathbf{a} = \frac{Q_{\text{enc}}}{\epsilon_0}
\]

\[
\oint_S \mathbf{B}\cdot d\mathbf{a} = 0
\]

\[
\oint_C \mathbf{E}\cdot d\mathbf{l}
= -\frac{d}{dt}\int_S \mathbf{B}\cdot d\mathbf{a}
\]

\[
\oint_C \mathbf{B}\cdot d\mathbf{l}
= \mu_0 I_{\text{enc}} + \mu_0 \epsilon_0 \frac{d}{dt}\int_S \mathbf{E}\cdot d\mathbf{a}
\]

---

## Continuity equation

Charge conservation gives:

\[
\frac{\partial \rho}{\partial t} + \nabla \cdot \mathbf{J} = 0
\]

Useful derivation route:
take divergence of Ampère-Maxwell law and use Gauss’s law.

---

# 2. Electromagnetic energy and Poynting theorem

## Electromagnetic energy density in vacuum

\[
u_{\text{em}} = \frac{\epsilon_0}{2} E^2 + \frac{1}{2\mu_0} B^2
\]

---

## Poynting vector

\[
\mathbf{S} = \frac{1}{\mu_0}\mathbf{E}\times \mathbf{B}
\]

Interpretation:
- direction of EM energy flow
- energy flux density
- units: power per unit area

---

## Poynting theorem

Differential form:

\[
\frac{\partial u_{\text{em}}}{\partial t}
+ \nabla \cdot \mathbf{S}
= -\mathbf{J}\cdot \mathbf{E}
\]

Integral form:

\[
\frac{d}{dt}\int_V u_{\text{em}}\, d\tau
= -\oint_S \mathbf{S}\cdot d\mathbf{a}
-\int_V \mathbf{J}\cdot \mathbf{E}\, d\tau
\]

Interpretation:
- field energy can change
- energy can flow through the boundary
- energy can be delivered to matter through \(\mathbf{J}\cdot\mathbf{E}\)

---

## Vacuum wave relation for energy flux

For a plane wave in vacuum:

\[
E = cB
\]

\[
u_{\text{em}} = \epsilon_0 E^2 = \frac{B^2}{\mu_0}
\]

\[
|\mathbf{S}| = \frac{1}{\mu_0}EB = cu_{\text{em}}
\]

Time average for sinusoidal waves:

\[
\langle S \rangle = \frac{1}{2\mu_0} E_0 B_0
\]

and with \(E_0 = cB_0\),

\[
\langle S \rangle = \frac{1}{2}\epsilon_0 c E_0^2
\]

---

# 3. Electromagnetic momentum and Maxwell stress tensor

## Momentum density in fields

\[
\mathbf{g} = \epsilon_0 \mathbf{E}\times \mathbf{B}
\]

Equivalent form using Poynting vector:

\[
\mathbf{g} = \frac{\mathbf{S}}{c^2}
\]

---

## Electromagnetic angular momentum density

\[
\mathbf{l} = \mathbf{r}\times \mathbf{g}
\]

Total angular momentum in fields:

\[
\mathbf{L}_{\text{em}} = \int \mathbf{r}\times \mathbf{g}\, d\tau
\]

---

## Maxwell stress tensor in vacuum

Component form:

\[
T_{ij}
=
\epsilon_0 \left(E_i E_j - \frac{1}{2}\delta_{ij} E^2\right)
+
\frac{1}{\mu_0}\left(B_i B_j - \frac{1}{2}\delta_{ij} B^2\right)
\]

Matrix form:
write all nine components \(T_{ij}\).

---

## Momentum conservation in EM

\[
\frac{\partial \mathbf{g}}{\partial t}
+
\nabla \cdot \mathbf{T}
=
-\mathbf{f}
\]

where \(\mathbf{f}\) is the force density on matter.

Integral force form:

\[
\mathbf{F}
=
\oint_S \mathbf{T}\cdot d\mathbf{a}
-
\frac{d}{dt}\int_V \mathbf{g}\, d\tau
\]

For static situations:

\[
\mathbf{F}
=
\oint_S \mathbf{T}\cdot d\mathbf{a}
\]

---

## Pressure from EM fields

For normal incidence of EM radiation on a perfectly absorbing surface:

\[
P = \frac{\langle S \rangle}{c}
\]

For perfect reflection:

\[
P = \frac{2\langle S \rangle}{c}
\]

Electrostatic pressure on a conductor surface:

\[
P = \frac{\epsilon_0}{2} E^2
\]

---

# 4. Potentials

## Scalar and vector potentials

\[
\mathbf{B} = \nabla \times \mathbf{A}
\]

\[
\mathbf{E} = -\nabla V - \frac{\partial \mathbf{A}}{\partial t}
\]

---

## Gauge transformations

\[
\mathbf{A}' = \mathbf{A} + \nabla \Lambda
\]

\[
V' = V - \frac{\partial \Lambda}{\partial t}
\]

These leave \(\mathbf{E}\) and \(\mathbf{B}\) unchanged.

---

## Coulomb gauge

\[
\nabla \cdot \mathbf{A} = 0
\]

---

## Lorenz gauge

\[
\nabla \cdot \mathbf{A}
+
\mu_0 \epsilon_0 \frac{\partial V}{\partial t}
= 0
\]

In Lorenz gauge, the potentials satisfy wave equations:

\[
\nabla^2 V - \mu_0 \epsilon_0 \frac{\partial^2 V}{\partial t^2}
= -\frac{\rho}{\epsilon_0}
\]

\[
\nabla^2 \mathbf{A} - \mu_0 \epsilon_0 \frac{\partial^2 \mathbf{A}}{\partial t^2}
= -\mu_0 \mathbf{J}
\]

---

## Retarded potentials

\[
V(\mathbf{r},t)
=
\frac{1}{4\pi \epsilon_0}
\int
\frac{\rho(\mathbf{r}', t_r)}{\mathcal{R}}
\, d\tau'
\]

\[
\mathbf{A}(\mathbf{r},t)
=
\frac{\mu_0}{4\pi}
\int
\frac{\mathbf{J}(\mathbf{r}', t_r)}{\mathcal{R}}
\, d\tau'
\]

where

\[
\mathcal{R} = |\mathbf{r} - \mathbf{r}'|
\]

and

\[
t_r = t - \frac{\mathcal{R}}{c}
\]

---

# 5. Electromagnetic waves in vacuum

## Wave equations in vacuum

Starting from Maxwell’s equations with \(\rho = 0\) and \(\mathbf{J}=0\):

\[
\nabla^2 \mathbf{E} = \mu_0 \epsilon_0 \frac{\partial^2 \mathbf{E}}{\partial t^2}
\]

\[
\nabla^2 \mathbf{B} = \mu_0 \epsilon_0 \frac{\partial^2 \mathbf{B}}{\partial t^2}
\]

or

\[
\nabla^2 \mathbf{E} = \frac{1}{c^2}\frac{\partial^2 \mathbf{E}}{\partial t^2}
\]

\[
\nabla^2 \mathbf{B} = \frac{1}{c^2}\frac{\partial^2 \mathbf{B}}{\partial t^2}
\]

---

## Plane wave form

For propagation along \(+\hat{x}\):

\[
\mathbf{E}(\mathbf{r},t) = \mathbf{E}_0 \cos(kx - \omega t)
\]

\[
\mathbf{B}(\mathbf{r},t) = \mathbf{B}_0 \cos(kx - \omega t)
\]

with:

\[
\omega = ck
\]

\[
\mathbf{E} \perp \mathbf{B}
\]

\[
\mathbf{E} \perp \hat{k}, \quad \mathbf{B} \perp \hat{k}
\]

\[
\mathbf{B} = \frac{1}{\omega}\mathbf{k}\times \mathbf{E}
\]

\[
B_0 = \frac{E_0}{c}
\]

---

# 6. Waves in linear media

## Constitutive relations

In simple linear isotropic media:

\[
\mathbf{D} = \epsilon \mathbf{E}
\]

\[
\mathbf{B} = \mu \mathbf{H}
\]

\[
\mathbf{J} = \sigma \mathbf{E}
\]

For nonmagnetic media often \(\mu \approx \mu_0\).

---

## Wave speed in a medium

\[
v = \frac{1}{\sqrt{\mu \epsilon}}
\]

Index of refraction:

\[
n = \frac{c}{v} = \sqrt{\frac{\mu \epsilon}{\mu_0 \epsilon_0}}
\]

For \(\mu \approx \mu_0\),

\[
n \approx \sqrt{\frac{\epsilon}{\epsilon_0}}
\]

---

## Plane waves in conducting media

In a conducting medium, Maxwell equations give a complex wave number.

Common form:

\[
\tilde{k}^2 = \mu \epsilon \omega^2 + i\mu \sigma \omega
\]

Write:

\[
\tilde{k} = k + i\kappa
\]

Then wave amplitude decays like:

\[
e^{-\kappa x}
\]

where \(\kappa\) is the attenuation constant.

---

## Skin depth / penetration depth

\[
\delta = \frac{1}{\kappa}
\]

For a good conductor:

\[
\delta \approx \sqrt{\frac{2}{\mu \sigma \omega}}
\]

---

## Good conductor approximation

For a good conductor:

\[
k \approx \kappa \approx \sqrt{\frac{\mu \sigma \omega}{2}}
\]

and

\[
\delta = \sqrt{\frac{2}{\mu \sigma \omega}}
\]

---

# 7. Reflection and transmission at interfaces

## Boundary conditions at an interface

With no free surface charge and no surface current unless specified:

### Tangential electric field continuous
\[
\mathbf{E}_{1t} = \mathbf{E}_{2t}
\]

### Tangential magnetic field
\[
\mathbf{H}_{1t} - \mathbf{H}_{2t} = \mathbf{K}_f \times \hat{n}
\]

If no surface current:

\[
\mathbf{H}_{1t} = \mathbf{H}_{2t}
\]

### Normal electric displacement
\[
D_{2n} - D_{1n} = \sigma_f
\]

### Normal magnetic field
\[
B_{2n} = B_{1n}
\]

---

## Wave impedance

In a medium:

\[
\eta = \sqrt{\frac{\mu}{\epsilon}}
\]

For nonmagnetic media:

\[
\eta \approx \sqrt{\frac{\mu_0}{\epsilon}}
\]

Vacuum impedance:

\[
\eta_0 = \sqrt{\frac{\mu_0}{\epsilon_0}}
\]

---

## Normal-incidence reflection and transmission amplitudes

For electric-field amplitudes at normal incidence:

\[
\frac{E_{0r}}{E_{0i}} = \frac{\eta_2 - \eta_1}{\eta_2 + \eta_1}
\]

\[
\frac{E_{0t}}{E_{0i}} = \frac{2\eta_2}{\eta_2 + \eta_1}
\]

If phrased using refractive indices for nonmagnetic dielectrics:

\[
\frac{E_{0r}}{E_{0i}} = \frac{n_1 - n_2}{n_1 + n_2}
\]

\[
\frac{E_{0t}}{E_{0i}} = \frac{2n_1}{n_1 + n_2}
\]

Use a consistent convention.

---

## Reflection coefficient and transmission coefficient

At normal incidence, intensity reflection coefficient:

\[
R = \left|\frac{E_{0r}}{E_{0i}}\right|^2
\]

Transmission coefficient depends on impedance/refractive index factors. For nonmagnetic media:

\[
T = \frac{4n_1 n_2}{(n_1+n_2)^2}
\]

for power transmission under standard normal-incidence assumptions.

Also:

\[
R + T = 1
\]

for lossless media.

---

## Ideal conductor limit

For an ideal conductor, reflected wave amplitude approaches the incident amplitude in magnitude, with phase reversal for tangential electric field:

\[
\frac{E_{0r}}{E_{0i}} \to -1
\]

So the conductor reflects essentially all incident wave power.

---

# 8. Dispersion and absorption

## Complex refractive index

In absorbing media one often writes:

\[
\tilde{n} = n + i\kappa_n
\]

Then the wave behaves like:

\[
e^{i(kx-\omega t)} e^{-\alpha x}
\]

with attenuation related to the imaginary part.

---

## General qualitative ideas

- **Dispersion**: phase velocity depends on frequency
- **Absorption**: amplitude decays as wave propagates
- **Conductors**: strong attenuation, short penetration depth
- **Good insulators**: small absorption, mostly propagating waves

---

# 9. Waveguides

## Rectangular waveguide dimensions

Take waveguide aligned with \(z\), with cross section:

- width \(l\) in \(x\)
- height \(h\) in \(y\)
- typically \(h < l\)

Boundary conditions require tangential \(E\) to vanish on conducting walls.

---

## Cutoff wavelength

For rectangular waveguide mode \((m,n)\):

\[
k_c^2 = \left(\frac{m\pi}{l}\right)^2 + \left(\frac{n\pi}{h}\right)^2
\]

Cutoff wavelength:

\[
\lambda_c = \frac{2}{\sqrt{(m/l)^2 + (n/h)^2}}
\]

Cutoff frequency:

\[
f_c = \frac{c}{\lambda_c}
\]

---

## Dominant mode in a rectangular waveguide

For \(h < l\), the mode with the largest cutoff wavelength and therefore the easiest propagation is usually:

\[
\text{TE}_{10}
\]

with

\[
\lambda_c = 2l
\]

---

## Propagation condition

A mode propagates if:

\[
\lambda < \lambda_c
\]

equivalently

\[
\omega > \omega_c
\]

Below cutoff, the mode is evanescent.

---

## Propagation constant

\[
\beta = \sqrt{k^2 - k_c^2}
\]

where

\[
k = \frac{\omega}{c}
\]

in vacuum-filled guide.

---

## Guide wavelength

\[
\lambda_g = \frac{2\pi}{\beta}
\]

---

## Phase velocity in guide

\[
v_p = \frac{\omega}{\beta}
\]

---

## Group velocity in guide

\[
v_g = \frac{d\omega}{d\beta}
\]

For ideal waveguides:

\[
v_p v_g = c^2
\]

---

## TE and TM notes

- TE: \(E_z = 0\)
- TM: \(B_z = 0\)

Field components are built from the longitudinal component and boundary conditions.

For rectangular waveguides, memorize the cutoff structure and dominant mode even if detailed component formulas must be re-derived.

---

# 10. Magnetic field from currents

## Biot–Savart law

\[
d\mathbf{B}
=
\frac{\mu_0}{4\pi}
\frac{I\, d\mathbf{l}\times \hat{\mathbf{r}}}{r^2}
\]

Use for:
- finite wires
- arcs
- loops
- composite current geometries

---

## Ampère’s law

\[
\oint \mathbf{B}\cdot d\mathbf{l}
=
\mu_0 I_{\text{enc}}
\]

Use when symmetry is strong enough.

---

## Long straight wire

\[
B(r) = \frac{\mu_0 I}{2\pi r}
\]

Direction from right-hand rule.

---

## Infinite cylindrical wire of radius \(a\), uniform current density \(j\)

Inside \((r<a)\):

\[
B(r) = \frac{\mu_0 j r}{2}
\]

Outside \((r\ge a)\):

\[
B(r) = \frac{\mu_0 j a^2}{2r}
\]

Equivalent total current:

\[
I = j\pi a^2
\]

---

## Circular arc field at the center

For an arc of radius \(R\) spanning angle \(\phi\) in radians:

\[
B = \frac{\mu_0 I \phi}{4\pi R}
\]

Special cases:

### Full loop
\[
B = \frac{\mu_0 I}{2R}
\]

### Semicircle
\[
B = \frac{\mu_0 I}{4R}
\]

### Quarter circle
\[
B = \frac{\mu_0 I}{8R}
\]

---

# 11. Magnetic dipoles and torque

## Magnetic dipole moment of a current loop

\[
\boldsymbol{\mu} = N I A \,\hat{n}
\]

Magnitude:

\[
\mu = NIA
\]

Direction from right-hand rule:
curl fingers with current, thumb gives \(\boldsymbol{\mu}\).

---

## Torque in external field

\[
\boldsymbol{\tau} = \boldsymbol{\mu}\times \mathbf{B}
\]

Magnitude:

\[
\tau = \mu B \sin\theta
\]

---

## Potential energy of a magnetic dipole

\[
U = -\boldsymbol{\mu}\cdot \mathbf{B}
\]

\[
U = -\mu B \cos\theta
\]

Stable equilibrium:

\[
\boldsymbol{\mu} \parallel \mathbf{B}
\]

Unstable equilibrium:

\[
\boldsymbol{\mu} \antiparallel \mathbf{B}
\]

---

# 12. Magnetic flux, Faraday’s law, and induction

## Magnetic flux

\[
\Phi_B = \int_S \mathbf{B}\cdot d\mathbf{a}
\]

For uniform \(B\) over a flat area \(A\):

\[
\Phi_B = BA\cos\theta
\]

where \(\theta\) is the angle between \(\mathbf{B}\) and the area vector.

---

## Faraday’s law

\[
\mathcal{E} = -\frac{d\Phi_B}{dt}
\]

For \(N\) turns:

\[
\mathcal{E} = -N\frac{d\Phi_B}{dt}
\]

---

## Lenz’s law

The induced current direction is such that the magnetic field it produces **opposes the change in flux**.

Not “opposes the field” in general — opposes the **change**.

---

## Ohm’s law for induced current

\[
I_{\text{ind}} = \frac{\mathcal{E}}{R}
\]

Use magnitude first if needed, then determine sign/direction with Lenz’s law.

---

## Motional emf

For a rod of length \(l\) moving with speed \(v\) perpendicular to \(B\):

\[
\mathcal{E} = Blv
\]

More generally, induction can occur because:
- \(B\) changes
- area changes
- orientation changes
- the loop moves through a spatially varying \(B\)

---

## Small-loop approximation in nonuniform \(B\)

If \(B\) is approximately uniform across the loop area but changes with position \(r\),

\[
\Phi_B \approx B(r) A
\]

Then if the loop moves with speed \(v_0\),

\[
\mathcal{E}
=
-\frac{d\Phi_B}{dt}
=
-A \frac{dB}{dr}\frac{dr}{dt}
\]

Magnitude:

\[
|\mathcal{E}| = A v_0 \left|\frac{dB}{dr}\right|
\]

---

## Loop moving near a long straight wire

Since

\[
B(r) = \frac{\mu_0 I}{2\pi r}
\]

then

\[
\frac{dB}{dr} = -\frac{\mu_0 I}{2\pi r^2}
\]

So with small-loop approximation:

\[
|\mathcal{E}| = A v_0 \frac{\mu_0 I}{2\pi r^2}
\]

---

## Loop moving near a thick wire outside the wire

Outside a thick wire:

\[
B(r) = \frac{\mu_0 j a^2}{2r}
\]

so

\[
\left|\frac{dB}{dr}\right|
=
\frac{\mu_0 j a^2}{2r^2}
\]

Thus

\[
|\mathcal{E}|
=
A v_0 \frac{\mu_0 j a^2}{2r^2}
\]

For a circular loop of radius \(b\),

\[
A = \pi b^2
\]

---

# 13. Electromagnetic self-energy and classical electron model

## Electric field energy

\[
U_E = \frac{\epsilon_0}{2}\int E^2\, d\tau
\]

## Magnetic field energy

\[
U_B = \frac{1}{2\mu_0}\int B^2\, d\tau
\]

## Total EM field energy

\[
U_{\text{em}} = \int \left(
\frac{\epsilon_0}{2}E^2 + \frac{1}{2\mu_0}B^2
\right)d\tau
\]

---

## Field momentum density

\[
\mathbf{g} = \epsilon_0 \mathbf{E}\times \mathbf{B}
\]

## Field angular momentum

\[
\mathbf{L}_{\text{em}} = \int \mathbf{r}\times \mathbf{g}\, d\tau
\]

These are the core ingredients in rotating charged-shell problems and classical electron model critiques.

---

## Einstein relation for field energy contribution

\[
E = mc^2
\]

If one tries to assign effective electromagnetic mass from field energy,

\[
m_{\text{em}} = \frac{U_{\text{em}}}{c^2}
\]

This is historically important but classically problematic in naive electron models.

---

# 14. Radiation basics

## Qualitative principles

- Accelerating charges radiate
- Uniform straight-line motion does not radiate
- Radiation fields fall like \(1/r\)
- Near fields often fall faster (\(1/r^2\), \(1/r^3\), etc.)

---

## Dipole radiation essentials

For oscillating electric dipole moment \(\mathbf{p}(t)\), the far field depends on \(\ddot{\mathbf{p}}\).

Angular distribution often scales like:

\[
\sin^2\theta
\]

This notebook sequence may later expand this into a dedicated computational lab.

---

# 15. Boundary-condition / interface quick-reference

## Electric field tangential boundary condition

\[
\mathbf{E}_{2t} - \mathbf{E}_{1t} = 0
\]

if no singular Faraday source across the boundary.

## Magnetic field normal condition

\[
B_{2n} = B_{1n}
\]

## Electric displacement normal jump

\[
D_{2n} - D_{1n} = \sigma_f
\]

## Magnetic field tangential jump

\[
\mathbf{H}_{2t} - \mathbf{H}_{1t} = \mathbf{K}_f \times \hat{n}
\]

These are crucial for reflection/transmission and conductor-interface problems.

---

# 16. Optical / layered-medium quick-reference

## Snell’s law

\[
n_1 \sin\theta_1 = n_2 \sin\theta_2
\]

At normal incidence:

\[
\theta_1 = \theta_2 = 0
\]

so the bending aspect disappears, but reflection and transmission remain.

---

## Critical angle

For \(n_1 > n_2\),

\[
\sin \theta_c = \frac{n_2}{n_1}
\]

Total internal reflection occurs for \(\theta_1 > \theta_c\).

---

## Normal-incidence visibility logic

At normal incidence through layered media:
- transmission is generally possible unless idealized perfect reflection/absorption dominates
- conductors strongly suppress penetration
- ideal conductors essentially do not transmit

---

# 17. Exam problem templates

## Template A: Poynting theorem / energy-flow problem

1. find \(\mathbf{E}\) and \(\mathbf{B}\)
2. compute
   \[
   u_{\text{em}} = \frac{\epsilon_0}{2}E^2 + \frac{1}{2\mu_0}B^2
   \]
3. compute
   \[
   \mathbf{S} = \frac{1}{\mu_0}\mathbf{E}\times\mathbf{B}
   \]
4. integrate \(\mathbf{S}\cdot d\mathbf{a}\) over a surface
5. compare with
   \[
   \frac{d}{dt}\int u_{\text{em}}\, d\tau
   \]

---

## Template B: Maxwell stress tensor / force-on-surface problem

1. determine fields in region
2. build \(T_{ij}\)
3. use
   \[
   \mathbf{F} = \oint \mathbf{T}\cdot d\mathbf{a}
   \]
4. if static, no momentum-storage term
5. compare with simpler electrostatic force laws if asked

---

## Template C: Induction + rotation / angular-momentum-transfer problem

1. identify changing flux
2. compute induced emf
3. determine induced electric field / torque direction
4. use Lenz’s law for sign
5. connect field changes to mechanical angular momentum

---

## Template D: Wave incidence on material interface

1. write incident/reflected/transmitted wave forms
2. apply boundary conditions
3. solve amplitude ratios
4. inspect phase shift
5. analyze ideal dielectric / good conductor / ideal conductor limits

---

## Template E: Thick-wire magnetic field

1. choose circular Amperian loop
2. inside:
   \[
   I_{\text{enc}} = j\pi r^2
   \]
3. outside:
   \[
   I_{\text{enc}} = j\pi a^2
   \]
4. solve \(B(2\pi r)=\mu_0 I_{\text{enc}}\)

---

## Template F: Arc / loop center field

1. identify radius \(R\) and subtended angle \(\phi\)
2. use
   \[
   B = \frac{\mu_0 I\phi}{4\pi R}
   \]
3. assign sign via right-hand rule
4. superpose all pieces

---

## Template G: Magnetic dipole torque

1. compute area
2. compute
   \[
   \mu = NIA
   \]
3. compute
   \[
   \tau = \mu B \sin\theta
   \]
4. stable equilibrium: \(\mu\parallel B\)

---

## Template H: Waveguide problem

1. identify dimensions \(l,h\)
2. choose TE/TM family
3. find allowed mode numbers \(m,n\)
4. compute cutoff:
   \[
   \lambda_c = \frac{2}{\sqrt{(m/l)^2 + (n/h)^2}}
   \]
5. identify dominant mode
6. write field pattern and sketch in cross section

---

## Template I: Moving loop near wire

1. compute \(B(r)\)
2. approximate flux as \(BA\) if loop is small
3. differentiate:
   \[
   \mathcal{E} = -A \frac{dB}{dr}\frac{dr}{dt}
   \]
4. induced current magnitude:
   \[
   I_{\text{ind}} = \frac{|\mathcal{E}|}{R}
   \]
5. determine direction with Lenz’s law

---

# 18. One-page compressed formula core

## Maxwell
\[
\nabla \cdot \mathbf{E} = \rho/\epsilon_0
\]
\[
\nabla \cdot \mathbf{B} = 0
\]
\[
\nabla \times \mathbf{E} = -\partial \mathbf{B}/\partial t
\]
\[
\nabla \times \mathbf{B} = \mu_0 \mathbf{J} + \mu_0\epsilon_0 \partial \mathbf{E}/\partial t
\]

## Conservation
\[
\partial \rho/\partial t + \nabla\cdot \mathbf{J} = 0
\]
\[
u_{\text{em}} = \frac{\epsilon_0}{2}E^2 + \frac{1}{2\mu_0}B^2
\]
\[
\mathbf{S} = \frac{1}{\mu_0}\mathbf{E}\times \mathbf{B}
\]
\[
\partial u_{\text{em}}/\partial t + \nabla\cdot \mathbf{S} = -\mathbf{J}\cdot\mathbf{E}
\]

## Momentum / stress
\[
\mathbf{g} = \epsilon_0 \mathbf{E}\times \mathbf{B} = \mathbf{S}/c^2
\]
\[
T_{ij}
=
\epsilon_0 \left(E_iE_j - \frac{1}{2}\delta_{ij}E^2\right)
+
\frac{1}{\mu_0}\left(B_iB_j - \frac{1}{2}\delta_{ij}B^2\right)
\]

## Potentials
\[
\mathbf{B} = \nabla\times \mathbf{A}
\]
\[
\mathbf{E} = -\nabla V - \partial \mathbf{A}/\partial t
\]

## Vacuum waves
\[
\nabla^2 \mathbf{E} = \frac{1}{c^2}\partial_t^2 \mathbf{E}
\]
\[
\nabla^2 \mathbf{B} = \frac{1}{c^2}\partial_t^2 \mathbf{B}
\]
\[
E = cB
\]

## Media
\[
\mathbf{D} = \epsilon \mathbf{E},\quad \mathbf{B}=\mu \mathbf{H},\quad \mathbf{J}=\sigma \mathbf{E}
\]
\[
v = 1/\sqrt{\mu\epsilon}
\]
\[
\delta \approx \sqrt{2/(\mu \sigma \omega)}
\]

## Interfaces
\[
r_E = \frac{\eta_2-\eta_1}{\eta_2+\eta_1}
\]
\[
t_E = \frac{2\eta_2}{\eta_2+\eta_1}
\]

## Waveguide
\[
k_c^2 = (m\pi/l)^2 + (n\pi/h)^2
\]
\[
\lambda_c = \frac{2}{\sqrt{(m/l)^2+(n/h)^2}}
\]

## Current-generated B
\[
d\mathbf{B} = \frac{\mu_0}{4\pi}\frac{I\,d\mathbf{l}\times \hat{\mathbf{r}}}{r^2}
\]
\[
\oint \mathbf{B}\cdot d\mathbf{l} = \mu_0 I_{\text{enc}}
\]
\[
B_{\text{wire}} = \frac{\mu_0 I}{2\pi r}
\]
\[
B_{\text{thick, in}} = \mu_0 j r /2
\]
\[
B_{\text{thick, out}} = \mu_0 j a^2 /(2r)
\]
\[
B_{\text{arc}} = \mu_0 I\phi /(4\pi R)
\]

## Dipoles
\[
\mu = NIA
\]
\[
\tau = \mu B \sin\theta
\]
\[
U = -\mu B \cos\theta
\]

## Induction
\[
\Phi_B = BA\cos\theta
\]
\[
\mathcal{E} = -d\Phi_B/dt
\]
\[
I_{\text{ind}} = \mathcal{E}/R
\]
\[
|\mathcal{E}| = A v_0 \left|dB/dr\right|
\]

---

# 19. Final study guidance

For this course, do not memorize formulas in isolation.

Group them into these five engines:

## Engine 1: Maxwell structure
Everything comes from Maxwell’s equations.

## Engine 2: Conservation
Energy, momentum, and angular momentum can live in fields.

## Engine 3: Boundary conditions
Most wave-interface problems reduce to correct boundary matching.

## Engine 4: Symmetry
Use Gauss/Ampère when symmetry is strong; use direct integration otherwise.

## Engine 5: Flux change
Induction is always about changing magnetic flux, whether by changing:
- field
- area
- orientation
- or position

If you organize the course this way, the formulas become much easier to retrieve and use.