# Master Formula Sheet — Relativity and Gravity

This sheet is organized for computational mastery across:
- Special Relativity
- Covariant Electromagnetism
- Tensor Calculus
- Curved Geometry
- General Relativity
- Schwarzschild and Cosmology

---

# 1. Units, constants, and conventions

## Speed of light and Newton's constant
- \( c \)
- \( G \)

## Common unit systems

### SI-like relativity conventions
- Keep \( c \) explicit
- Keep \( G \) explicit

### Geometrized units
- \( c = 1 \)
- \( G = 1 \)

Then:
- time has units of length
- mass has units of length

Useful conversion ideas:
- \( 1 \text{ s} \leftrightarrow c \text{ meters} \)
- \( M \leftrightarrow \dfrac{GM}{c^2} \)

## Metric signature
Most of this sheet assumes the Minkowski signature:
- \( \eta_{\mu\nu} = \mathrm{diag}(-1,+1,+1,+1) \)

So:
- timelike intervals have \( ds^2 < 0 \)
- null intervals have \( ds^2 = 0 \)
- spacelike intervals have \( ds^2 > 0 \)

---

# 2. Galilean vs Lorentz structure

## Galilean transformation
For relative speed \(v\) in the \(x\)-direction:
- \( x' = x - vt \)
- \( y' = y \)
- \( z' = z \)
- \( t' = t \)

## Lorentz factor
- \( \gamma = \dfrac{1}{\sqrt{1-v^2/c^2}} \)

## Standard Lorentz transformation
For a boost in the \(x\)-direction:
- \( x' = \gamma(x-vt) \)
- \( t' = \gamma\left(t-\dfrac{vx}{c^2}\right) \)
- \( y' = y \)
- \( z' = z \)

Inverse transformation:
- \( x = \gamma(x'+vt') \)
- \( t = \gamma\left(t'+\dfrac{vx'}{c^2}\right) \)

---

# 3. Time dilation, length contraction, simultaneity

## Proper time
If two events occur at the same place in some frame:
- \( \Delta \tau \) = proper time

Time dilation:
- \( \Delta t = \gamma \Delta \tau \)

## Proper length
If an object is at rest in some frame:
- \( L_0 \) = proper length

Length contraction:
- \( L = \dfrac{L_0}{\gamma} \)

## Relativity of simultaneity
Two events simultaneous in one frame:
- \( \Delta t = 0 \)

Then in another boosted frame:
- \( \Delta t' = -\gamma \dfrac{v\Delta x}{c^2} \)

So simultaneity is frame-dependent.

---

# 4. Minkowski spacetime and invariant interval

## Spacetime coordinates
- \( x^\mu = (ct, x, y, z) \)

## Invariant interval
- \( ds^2 = \eta_{\mu\nu} dx^\mu dx^\nu \)

Explicitly:
- \( ds^2 = -c^2 dt^2 + dx^2 + dy^2 + dz^2 \)

For finite separations:
- \( \Delta s^2 = -c^2 \Delta t^2 + \Delta x^2 + \Delta y^2 + \Delta z^2 \)

## Classification of intervals
### Timelike
- \( \Delta s^2 < 0 \)

### Null
- \( \Delta s^2 = 0 \)

### Spacelike
- \( \Delta s^2 > 0 \)

## Causal meaning
### Timelike-separated events
There exists a frame in which:
- they happen at the same spatial location

### Spacelike-separated events
There exists a frame in which:
- they happen simultaneously

### Null-separated events
- connected by lightlike propagation

---

# 5. Proper time and worldlines

## Proper time along a worldline
- \( d\tau = dt \sqrt{1-\dfrac{v^2}{c^2}} \)

Equivalently:
- \( ds^2 = -c^2 d\tau^2 \)

## Worldline parameterization
- \( x^\mu(\tau) \)

Then:
- \( U^\mu = \dfrac{dx^\mu}{d\tau} \)

---

# 6. Velocity transformation and Doppler effect

## Velocity transformation for boost along x

### Parallel component
- \( u'_{\parallel} = \dfrac{u_{\parallel}-v}{1-\dfrac{vu_{\parallel}}{c^2}} \)

### Perpendicular component
- \( u'_{\perp} = \dfrac{u_{\perp}}{\gamma\left(1-\dfrac{vu_{\parallel}}{c^2}\right)} \)

In components:
- \( u'_x = \dfrac{u_x-v}{1-\dfrac{vu_x}{c^2}} \)
- \( u'_y = \dfrac{u_y}{\gamma\left(1-\dfrac{vu_x}{c^2}\right)} \)
- \( u'_z = \dfrac{u_z}{\gamma\left(1-\dfrac{vu_x}{c^2}\right)} \)

## Speed of light invariance
If \( |\mathbf{u}| = c \) in one inertial frame, then:
- \( |\mathbf{u}'| = c \)

## Longitudinal relativistic Doppler shift
For source and observer moving along line of sight:
- \( \nu' = \nu \sqrt{\dfrac{1-\beta}{1+\beta}} \) for recession
- \( \nu' = \nu \sqrt{\dfrac{1+\beta}{1-\beta}} \) for approach

where:
- \( \beta = v/c \)

Using wavelength:
- \( \lambda' = \lambda \sqrt{\dfrac{1+\beta}{1-\beta}} \) for recession
- \( \lambda' = \lambda \sqrt{\dfrac{1-\beta}{1+\beta}} \) for approach

---

# 7. Four-vectors

## General definition
A four-vector transforms under Lorentz transformations as:
- \( A'^\mu = \Lambda^\mu{}_\nu A^\nu \)

## Position four-vector
- \( x^\mu = (ct, x, y, z) \)

## Four-velocity
- \( U^\mu = \dfrac{dx^\mu}{d\tau} \)

Explicitly:
- \( U^\mu = \gamma(c, \mathbf{v}) \)

Norm:
- \( U^\mu U_\mu = -c^2 \)

## Four-momentum
- \( p^\mu = m U^\mu \)

Explicitly:
- \( p^\mu = (\gamma mc, \gamma m \mathbf{v}) \)

Often written as:
- \( p^\mu = \left(\dfrac{E}{c}, \mathbf{p}\right) \)

with:
- \( E = \gamma mc^2 \)
- \( \mathbf{p} = \gamma m \mathbf{v} \)

## Invariant mass relation
- \( p^\mu p_\mu = -m^2 c^2 \)

Equivalent energy-momentum relation:
- \( E^2 = p^2 c^2 + m^2 c^4 \)

## Recovering ordinary velocity from four-momentum
- \( \mathbf{v} = \dfrac{\mathbf{p} c^2}{E} \)

or with time component \(p^0\):
- \( \mathbf{v} = \dfrac{c \mathbf{p}}{p^0} \)

---

# 8. Relativistic energy and momentum

## Total energy
- \( E = \gamma mc^2 \)

## Rest energy
- \( E_0 = mc^2 \)

## Kinetic energy
- \( K = (\gamma - 1) mc^2 \)

## Relativistic momentum
- \( \mathbf{p} = \gamma m \mathbf{v} \)

## Massless particle relation
For \(m=0\):
- \( E = pc \)

---

# 9. Four-force and relativistic dynamics

## Four-force
- \( f^\mu = \dfrac{dp^\mu}{d\tau} \)

Also:
- \( f^\mu = \gamma\left(\dfrac{\mathbf{F}\cdot\mathbf{v}}{c}, \mathbf{F}\right) \)

depending on convention/order.

## Orthogonality of four-acceleration and four-velocity
If:
- \( a^\mu = \dfrac{dU^\mu}{d\tau} \)

then:
- \( a^\mu U_\mu = 0 \)

## Force and momentum
Ordinary three-force:
- \( \mathbf{F} = \dfrac{d\mathbf{p}}{dt} \)

## Constant force in 1D
If \(F\) is constant along \(x\):
- \( p_x(t) = Ft \)

Then:
- \( v(t) = \dfrac{Ft}{\sqrt{m^2 + F^2 t^2/c^2}} \)

and
- \( E(t) = \sqrt{m^2 c^4 + p^2 c^2} \)

---

# 10. Lorentz matrices

## Boost in x-direction
- \( \Lambda^\mu{}_\nu =
\begin{pmatrix}
\gamma & -\beta\gamma & 0 & 0 \\
-\beta\gamma & \gamma & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1
\end{pmatrix} \)

if coordinates are ordered as:
- \( (ct, x, y, z) \)

## Boost in z-direction
- \( \Lambda^\mu{}_\nu =
\begin{pmatrix}
\gamma & 0 & 0 & -\beta\gamma \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & 0 \\
-\beta\gamma & 0 & 0 & \gamma
\end{pmatrix} \)

---

# 11. Collisions, decays, and invariant methods

## Conservation of four-momentum
- \( \sum p^\mu_{\text{in}} = \sum p^\mu_{\text{out}} \)

## Invariant Mandelstam-like combination for total system
- \( P^\mu = \sum_i p_i^\mu \)

Then:
- \( P^\mu P_\mu = -M_{\text{sys}}^2 c^2 \)

This is frame-invariant.

## Center-of-momentum frame
Defined by:
- \( \sum \mathbf{p} = 0 \)

Useful for:
- beam collisions
- threshold calculations
- decay kinematics

---

# 12. Minkowski metric and tensor index operations

## Minkowski metric
- \( \eta_{\mu\nu} = \mathrm{diag}(-1,+1,+1,+1) \)

## Inverse metric
- \( \eta^{\mu\nu} = \mathrm{diag}(-1,+1,+1,+1) \)

## Raising and lowering indices
- \( A_\mu = \eta_{\mu\nu} A^\nu \)
- \( A^\mu = \eta^{\mu\nu} A_\nu \)

## Scalar product
- \( A \cdot B = \eta_{\mu\nu} A^\mu B^\nu \)

---

# 13. General coordinate transformations and Jacobians

## Coordinate transformation
- \( x'^\mu = x'^\mu(x^\nu) \)

## Jacobian
- \( \dfrac{\partial x'^\mu}{\partial x^\nu} \)

## Contravariant vector transformation
- \( V'^\mu = \dfrac{\partial x'^\mu}{\partial x^\nu} V^\nu \)

## Covariant vector transformation
- \( \omega'_\mu = \dfrac{\partial x^\nu}{\partial x'^\mu} \omega_\nu \)

## Rank-(2,0) tensor
- \( T'^{\mu\nu} = \dfrac{\partial x'^\mu}{\partial x^\alpha}\dfrac{\partial x'^\nu}{\partial x^\beta}T^{\alpha\beta} \)

## Rank-(0,2) tensor
- \( T'_{\mu\nu} = \dfrac{\partial x^\alpha}{\partial x'^\mu}\dfrac{\partial x^\beta}{\partial x'^\nu}T_{\alpha\beta} \)

## Mixed tensor
- \( T'^\mu{}_\nu = \dfrac{\partial x'^\mu}{\partial x^\alpha}\dfrac{\partial x^\beta}{\partial x'^\nu}T^\alpha{}_\beta \)

## Jacobian inverse relation
- \( \dfrac{\partial x^\mu}{\partial x'^\alpha}\dfrac{\partial x'^\alpha}{\partial x^\nu} = \delta^\mu{}_\nu \)

---

# 14. Metrics and line elements

## General line element
- \( ds^2 = g_{\mu\nu} dx^\mu dx^\nu \)

## Inverse metric
- \( g^{\mu\alpha} g_{\alpha\nu} = \delta^\mu{}_\nu \)

## Raising and lowering
- \( V_\mu = g_{\mu\nu}V^\nu \)
- \( V^\mu = g^{\mu\nu}V_\nu \)

## Length / norm
- \( |V|^2 = g_{\mu\nu}V^\mu V^\nu \)

---

# 15. Euclidean and spherical-coordinate geometry

## 3D Euclidean metric in Cartesian coordinates
- \( ds^2 = dx^2 + dy^2 + dz^2 \)

## 3D Euclidean metric in spherical coordinates
- \( ds^2 = dr^2 + r^2 d\theta^2 + r^2 \sin^2\theta \, d\phi^2 \)

## Unit sphere metric
For \(r=a\):
- \( ds^2 = a^2(d\theta^2 + \sin^2\theta \, d\phi^2) \)

## Area element on sphere
- \( dA = a^2 \sin\theta \, d\theta \, d\phi \)

## Sphere area
- \( A = 4\pi a^2 \)

---

# 16. Metric from coordinate transformations

If \(x^i = x^i(u^a)\), then:
- \( g_{ab} = \dfrac{\partial x^i}{\partial u^a}\dfrac{\partial x^j}{\partial u^b}\delta_{ij} \)

This is the pullback metric.

Useful workflow:
1. write Cartesian coordinates in terms of new coordinates
2. compute differentials
3. substitute into \(ds^2\)
4. read off metric components

---

# 17. Determinant, volume element, invariant volume

## Determinant of the metric
- \( g = \det(g_{\mu\nu}) \)

## Invariant volume element
In \(d\) dimensions:
- \( dV = \sqrt{|\det g|}\, dx^1 dx^2 \cdots dx^d \)

## Coordinate-invariant volume
- \( \int_D \sqrt{|g|}\, d^d x \)

---

# 18. Tensor contraction and symmetry

## Contraction
Contract one upper and one lower index:
- \( A^\mu{}_\mu \)

## Symmetric tensor
- \( T_{\mu\nu} = T_{\nu\mu} \)

## Antisymmetric tensor
- \( A_{\mu\nu} = -A_{\nu\mu} \)

## Symmetric × antisymmetric contraction
If \(S_{\mu\nu}\) symmetric and \(A^{\mu\nu}\) antisymmetric:
- \( S_{\mu\nu} A^{\mu\nu} = 0 \)

---

# 19. Electromagnetic field tensor

## Field tensor \(F_{\mu\nu}\)
Using signature \((- + + +)\) and standard conventions:

- \( F_{0i} = -E_i \)
- \( F_{i0} = +E_i \)
- \( F_{ij} = -\epsilon_{ijk} B_k \)

A standard matrix form is:
- \( F_{\mu\nu} =
\begin{pmatrix}
0 & -E_x & -E_y & -E_z \\
E_x & 0 & -B_z & B_y \\
E_y & B_z & 0 & -B_x \\
E_z & -B_y & B_x & 0
\end{pmatrix} \)

Exact signs depend on convention, so stay consistent with the course convention.

## Dual field tensor
- \( \tilde{F}^{\mu\nu} = \dfrac{1}{2}\epsilon^{\mu\nu\rho\sigma}F_{\rho\sigma} \)

---

# 20. Covariant Maxwell equations

## Inhomogeneous Maxwell equations
- \( \partial_\mu F^{\mu\nu} = \mu_0 J^\nu \)

or in Gaussian/natural units with altered constants depending on convention.

## Homogeneous Maxwell equations
- \( \partial_\mu \tilde{F}^{\mu\nu} = 0 \)

## Four-current
- \( J^\mu = (c\rho, \mathbf{J}) \)

---

# 21. Covariant Lorentz force

## Four-force form
- \( \dfrac{dp^\mu}{d\tau} = q F^\mu{}_\nu U^\nu \)

## Ordinary three-force form
- \( \mathbf{F} = q(\mathbf{E} + \mathbf{v}\times\mathbf{B}) \)

---

# 22. Gauge freedom and potentials

## Four-potential
- \( A^\mu = \left(\dfrac{\phi}{c}, \mathbf{A}\right) \)

## Field tensor from potential
- \( F_{\mu\nu} = \partial_\mu A_\nu - \partial_\nu A_\mu \)

## Gauge transformation
- \( A_\mu \to A_\mu + \partial_\mu \Lambda \)

## Lorenz gauge
- \( \partial_\mu A^\mu = 0 \)

---

# 23. Electromagnetic invariants

Two important Lorentz invariants:

## First invariant
- \( F_{\mu\nu}F^{\mu\nu} \propto B^2 - \dfrac{E^2}{c^2} \)

In SI-style conventions:
- \( F_{\mu\nu}F^{\mu\nu} = 2\left(B^2 - \dfrac{E^2}{c^2}\right) \)

depending on normalization convention.

## Second invariant
- \( \tilde{F}_{\mu\nu}F^{\mu\nu} \propto \mathbf{E}\cdot\mathbf{B} \)

Typically:
- \( \tilde{F}_{\mu\nu}F^{\mu\nu} = -\dfrac{4}{c}\mathbf{E}\cdot\mathbf{B} \)

again depending on convention.

---

# 24. Stress-energy tensor

## Electromagnetic stress-energy tensor
- \( T^{\mu\nu}_{\text{EM}} = \dfrac{1}{\mu_0}\left(F^{\mu\alpha}F^\nu{}_\alpha - \dfrac{1}{4}\eta^{\mu\nu}F^{\alpha\beta}F_{\alpha\beta}\right) \)

## Conservation law
- \( \partial_\mu T^{\mu\nu} = 0 \)

in vacuum / source-free situations, or modified by source terms otherwise.

---

# 25. Christoffel symbols

## Definition
- \( \Gamma^\rho{}_{\mu\nu} = \dfrac{1}{2}g^{\rho\sigma}\left(\partial_\mu g_{\sigma\nu} + \partial_\nu g_{\sigma\mu} - \partial_\sigma g_{\mu\nu}\right) \)

These are not tensor components.

---

# 26. Covariant derivative

## Scalar
- \( \nabla_\mu \phi = \partial_\mu \phi \)

## Covector
- \( \nabla_\mu \omega_\nu = \partial_\mu \omega_\nu - \Gamma^\rho{}_{\mu\nu}\omega_\rho \)

## Vector
- \( \nabla_\mu V^\nu = \partial_\mu V^\nu + \Gamma^\nu{}_{\mu\rho}V^\rho \)

## Rank-(1,1) tensor
- \( \nabla_\mu T^\nu{}_\rho = \partial_\mu T^\nu{}_\rho + \Gamma^\nu{}_{\mu\sigma}T^\sigma{}_\rho - \Gamma^\sigma{}_{\mu\rho}T^\nu{}_\sigma \)

## Divergence of vector
- \( \nabla_\mu V^\mu = \partial_\mu V^\mu + \Gamma^\mu{}_{\mu\nu}V^\nu \)

Also:
- \( \nabla_\mu V^\mu = \dfrac{1}{\sqrt{|g|}}\partial_\mu\left(\sqrt{|g|}V^\mu\right) \)

## Laplacian / d'Alembertian on scalar
- \( \Box \phi = \nabla_\mu \nabla^\mu \phi \)

In Riemannian-signature cases:
- \( \nabla_\mu \nabla^\mu \phi = \dfrac{1}{\sqrt{|g|}} \partial_\mu \left(\sqrt{|g|} g^{\mu\nu}\partial_\nu \phi\right) \)

---

# 27. Parallel transport

A vector \(V^\mu\) parallel transported along curve \(x^\mu(\lambda)\) satisfies:
- \( \dfrac{dV^\mu}{d\lambda} + \Gamma^\mu{}_{\nu\rho}\dfrac{dx^\nu}{d\lambda}V^\rho = 0 \)

This preserves inner products under Levi-Civita transport.

---

# 28. Geodesics

## Geodesic equation
- \( \dfrac{d^2 x^\rho}{d\lambda^2} + \Gamma^\rho{}_{\mu\nu}\dfrac{dx^\mu}{d\lambda}\dfrac{dx^\nu}{d\lambda} = 0 \)

If \(\lambda=\tau\) for timelike motion, this is proper-time parameterization.

## Geodesics from action
Extremize:
- \( S = \int ds \)

or equivalently:
- \( S = \int g_{\mu\nu}\dot{x}^\mu\dot{x}^\nu d\lambda \)

up to reparameterization issues.

---

# 29. Curvature

## Riemann tensor
- \( R^\rho{}_{\sigma\mu\nu} =
\partial_\mu \Gamma^\rho{}_{\nu\sigma}
- \partial_\nu \Gamma^\rho{}_{\mu\sigma}
+ \Gamma^\rho{}_{\mu\lambda}\Gamma^\lambda{}_{\nu\sigma}
- \Gamma^\rho{}_{\nu\lambda}\Gamma^\lambda{}_{\mu\sigma} \)

## Ricci tensor
- \( R_{\mu\nu} = R^\rho{}_{\mu\rho\nu} \)

## Ricci scalar
- \( R = g^{\mu\nu}R_{\mu\nu} \)

## Einstein tensor
- \( G_{\mu\nu} = R_{\mu\nu} - \dfrac{1}{2}Rg_{\mu\nu} \)

---

# 30. Einstein field equations

## Einstein equation
- \( G_{\mu\nu} + \Lambda g_{\mu\nu} = 8\pi G \, T_{\mu\nu} \)

or with \(c\) explicit:
- \( G_{\mu\nu} + \Lambda g_{\mu\nu} = \dfrac{8\pi G}{c^4} T_{\mu\nu} \)

## Vacuum Einstein equation
- \( R_{\mu\nu} = 0 \)

when:
- \( T_{\mu\nu}=0 \)
- \( \Lambda=0 \)

## Einstein–Maxwell system
- Einstein equation with \(T_{\mu\nu}^{\text{EM}}\)
- plus Maxwell equations in curved spacetime

---

# 31. Conserved currents and Killing vectors

## Killing equation
- \( \nabla_{(\mu}K_{\nu)} = 0 \)

## Conserved current from Killing vector
If:
- \( \nabla_\mu T^{\mu\nu} = 0 \)

then:
- \( J^\mu = T^{\mu\nu}K_\nu \)

satisfies:
- \( \nabla_\mu J^\mu = 0 \)

---

# 32. Weak-field gravity and Newtonian limit

## Weak-field metric
- \( g_{\mu\nu} = \eta_{\mu\nu} + h_{\mu\nu} \)
with:
- \( |h_{\mu\nu}| \ll 1 \)

## Inverse metric to first order
- \( g^{\mu\nu} = \eta^{\mu\nu} - h^{\mu\nu} + O(h^2) \)

## Newtonian-limit metric
Typically:
- \( g_{00} \approx -(1 + 2\Phi/c^2) \)

Then geodesic motion reduces to:
- \( \dfrac{d^2 \mathbf{r}}{dt^2} = -\nabla \Phi \)

## Poisson equation
- \( \nabla^2 \Phi = 4\pi G \rho \)

---

# 33. Cosmological constant and de Sitter-type relation

## Vacuum with cosmological constant
- \( G_{\mu\nu} + \Lambda g_{\mu\nu} = 0 \)

For de Sitter-like solutions:
- curvature scale is set by \( \Lambda \)

In FRW-like flat expanding coordinates with
- \( ds^2 = -dt^2 + e^{2Ht}(dx^2+dy^2+dz^2) \)

one finds:
- \( \Lambda = 3H^2 \)

when units/conventions are standard and \(c=1\).

---

# 34. Simple cosmology / FRW-type notebook formulas

For flat FRW metric:
- \( ds^2 = -dt^2 + R^2(t)(dr^2 + r^2 d\theta^2 + r^2\sin^2\theta\, d\phi^2) \)

## Hubble parameter
- \( H = \dfrac{\dot{R}}{R} \)

This metric has:
- flat spatial slices at fixed \(t\)
- time-dependent spacetime curvature in general

---

# 35. Schwarzschild geometry

## Schwarzschild metric
- \( ds^2 = -\left(1-\dfrac{2GM}{rc^2}\right)c^2dt^2 + \left(1-\dfrac{2GM}{rc^2}\right)^{-1}dr^2 + r^2(d\theta^2+\sin^2\theta\,d\phi^2) \)

In geometrized units \(G=c=1\):
- \( ds^2 = -\left(1-\dfrac{2M}{r}\right)dt^2 + \left(1-\dfrac{2M}{r}\right)^{-1}dr^2 + r^2(d\theta^2+\sin^2\theta\,d\phi^2) \)

## Schwarzschild radius
- \( r_s = \dfrac{2GM}{c^2} \)

or in geometrized units:
- \( r_s = 2M \)

---

# 36. Static observers in Schwarzschild spacetime

For a static observer:
- \( r,\theta,\phi = \text{const} \)

## Proper time relation
- \( d\tau = \sqrt{1-\dfrac{2M}{r}}\, dt \)

in geometrized units.

So coordinate time and local proper time differ.

## Static observer is not geodesic
A static observer outside Schwarzschild generally has nonzero proper acceleration.

---

# 37. Gravitational redshift

For light emitted at radius \(r_e\) and observed at radius \(r_o\) by static observers in Schwarzschild:

- \( \dfrac{\nu_o}{\nu_e} =
\sqrt{\dfrac{1-2M/r_e}{1-2M/r_o}} \)

If observer is very far away:
- \( r_o \to \infty \)

then:
- \( \nu_\infty = \nu_e \sqrt{1-\dfrac{2M}{r_e}} \)

Equivalently for wavelength:
- \( \lambda_\infty = \dfrac{\lambda_e}{\sqrt{1-2M/r_e}} \)

So deeper gravitational well means redshift to longer wavelength.

---

# 38. Embedding and induced geometry

## Induced metric on submanifold
Take ambient metric and restrict to:
- fixed coordinates
- or pull back by embedding map

Example: Schwarzschild equatorial spatial slice
- \( t = \text{const} \)
- \( \theta = \pi/2 \)

gives:
- \( ds^2 = \left(1-\dfrac{2M}{r}\right)^{-1}dr^2 + r^2 d\phi^2 \)

This is not flat.

## Euclidean embedding strategy
For surface of revolution \(z=z(r)\) in Euclidean 3-space:
- \( ds^2 = (1+z'(r)^2)dr^2 + r^2 d\phi^2 \)

Match to target metric to solve for \(z(r)\).

---

# 39. Sphere geometry formulas

## Unit sphere metric
- \( ds^2 = d\theta^2 + \sin^2\theta\, d\phi^2 \)

## Christoffel symbols for unit sphere
Nonzero independent ones:
- \( \Gamma^\theta_{\phi\phi} = -\sin\theta\cos\theta \)
- \( \Gamma^\phi_{\theta\phi} = \Gamma^\phi_{\phi\theta} = \cot\theta \)

## Area of spherical cap
For sphere radius \(a\), cap \(0 \le \theta \le \theta_0\):
- \( A = 2\pi a^2(1-\cos\theta_0) \)

## Geodesic radius of cap
- \( R = a\theta_0 \)

For small \(\theta_0\):
- \( A \approx \pi R^2 \)

---

# 40. Useful divergence and Laplacian formulas on unit sphere

For metric:
- \( ds^2 = d\theta^2 + \sin^2\theta\, d\phi^2 \)

## Divergence of vector \(V^\mu\)
- \( \nabla_\mu V^\mu = \dfrac{1}{\sin\theta}\partial_\theta(\sin\theta\,V^\theta) + \partial_\phi V^\phi \)

more precisely, if \(V^\phi\) is contravariant component:
- \( \nabla_\mu V^\mu = \dfrac{1}{\sin\theta}\partial_\theta(\sin\theta\,V^\theta) + \partial_\phi V^\phi \)

## Scalar Laplacian
- \( \nabla_\mu \nabla^\mu \phi =
\dfrac{1}{\sin\theta}\partial_\theta(\sin\theta\,\partial_\theta\phi)
+ \dfrac{1}{\sin^2\theta}\partial_\phi^2 \phi \)

---

# 41. Common computational workflows

## Workflow A: SR event problem
1. compute \( \Delta x^\mu \)
2. compute invariant interval
3. classify as timelike / spacelike / null
4. choose frame using Lorentz transformation if needed
5. solve simultaneity / same-position condition

## Workflow B: four-vector mechanics
1. build \(U^\mu\), \(p^\mu\), \(f^\mu\)
2. use invariant \(p^\mu p_\mu\)
3. impose conservation of four-momentum
4. extract physical energies and speeds

## Workflow C: metric and tensor problem
1. write line element
2. read off \(g_{\mu\nu}\)
3. invert to get \(g^{\mu\nu}\)
4. raise/lower indices
5. compute determinant and invariant measure

## Workflow D: curved-geometry problem
1. compute Christoffels
2. compute covariant derivatives or geodesics
3. compute Ricci / Einstein tensor if needed
4. plug into Einstein equations

## Workflow E: Schwarzschild problem
1. identify static / radial / null / timelike setup
2. use Schwarzschild metric
3. exploit symmetries or conserved quantities
4. compute redshift / acceleration / geodesic properties

---

# 42. Quick checklist of highest-yield formulas

If you only need the most exam-recurrent formulas, memorize these first:

## SR core
- \( \gamma = 1/\sqrt{1-v^2/c^2} \)
- \( x' = \gamma(x-vt) \)
- \( t' = \gamma(t-vx/c^2) \)
- \( ds^2 = -c^2dt^2 + dx^2 + dy^2 + dz^2 \)
- \( U^\mu = \gamma(c,\mathbf{v}) \)
- \( p^\mu = (E/c,\mathbf{p}) \)
- \( E^2 = p^2 c^2 + m^2 c^4 \)
- \( \mathbf{p} = \gamma m\mathbf{v} \)

## Velocity / Doppler
- \( u'_x = \dfrac{u_x-v}{1-vu_x/c^2} \)
- \( u'_\perp = \dfrac{u_\perp}{\gamma(1-vu_x/c^2)} \)
- \( \lambda' = \lambda \sqrt{\dfrac{1+\beta}{1-\beta}} \) for recession

## Tensor / geometry
- \( ds^2 = g_{\mu\nu}dx^\mu dx^\nu \)
- \( \Gamma^\rho{}_{\mu\nu} = \dfrac12 g^{\rho\sigma}(g_{\sigma\mu,\nu}+g_{\sigma\nu,\mu}-g_{\mu\nu,\sigma}) \)
- \( \nabla_\mu V^\nu = \partial_\mu V^\nu + \Gamma^\nu{}_{\mu\rho}V^\rho \)
- \( dV = \sqrt{|g|}\,d^dx \)

## Curvature / GR
- \( R_{\mu\nu} = R^\rho{}_{\mu\rho\nu} \)
- \( G_{\mu\nu} = R_{\mu\nu} - \frac12 R g_{\mu\nu} \)
- \( G_{\mu\nu} + \Lambda g_{\mu\nu} = \dfrac{8\pi G}{c^4}T_{\mu\nu} \)

## Schwarzschild
- \( ds^2 = -(1-2M/r)dt^2 + (1-2M/r)^{-1}dr^2 + r^2 d\Omega^2 \)
- \( r_s = 2M \) in \(G=c=1\)
- \( d\tau = \sqrt{1-2M/r}\,dt \)
- \( \nu_\infty = \nu_e\sqrt{1-2M/r_e} \)

---

# 43. Final conceptual summary

The backbone of the combined course is:

- **SR kinematics** gives invariant spacetime structure.
- **Four-vectors and tensors** make the physics frame-independent.
- **Covariant electromagnetism** shows how field theory fits spacetime symmetry.
- **Metrics and covariant derivatives** turn coordinates into geometry.
- **Curvature** measures the failure of flatness.
- **Einstein’s equation** ties geometry to matter.
- **Schwarzschild and cosmology** show what that geometry does physically.

So the master progression is:

**events → intervals → four-vectors → tensors → metrics → covariant derivatives → curvature → Einstein equations → exact spacetimes**

---