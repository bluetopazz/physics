# Analytical Mechanics — Unified Master Formula Sheet

## Purpose

This sheet consolidates the major formulas, structures, identities, and problem-solving templates that recur across the course materials:

- differential equations and oscillators
- Green's functions and Fourier methods
- coordinate systems, rotations, and metrics
- vector algebra and index notation
- Newtonian and central-force dynamics
- calculus of variations
- Lagrangian mechanics
- geodesics and geometric mechanics
- Hamiltonian mechanics and Poisson brackets
- small oscillations and normal modes
- dissipation and nonlinear dynamics
- relativity review
- PDE/continuum/field-theory extensions

This is a **master compression sheet**, not a substitute for derivations.
Use it to recognize structures fast, reconstruct arguments, and organize exam solutions.

---

# 1. Differential Equations and Oscillators

## 1.1 First-order linear ODE

Standard form:

\[
\frac{dx}{dt} + k(t)x = f(t)
\]

### Homogeneous case
\[
\frac{dx}{dt} + k(t)x = 0
\]

Solution:
\[
x(t) = C \exp\left(-\int^t k(s)\,ds\right)
\]

If \(k\) is constant:
\[
x(t) = x_0 e^{-kt}
\]

Interpretation:

- \(k>0\): exponential decay
- \(k=0\): constant solution
- \(k<0\): exponential growth

---

## 1.2 Integrating factor

Given
\[
\frac{dx}{dt} + k(t)x = f(t)
\]

Choose integrating factor
\[
\mu(t) = \exp\left(\int^t k(s)\,ds\right)
\]

Then
\[
\frac{d}{dt}\big[\mu(t)x(t)\big] = \mu(t)f(t)
\]

So
\[
x(t)=\frac{1}{\mu(t)}\left(C+\int^t \mu(s)f(s)\,ds\right)
\]

---

## 1.3 Derivative operator as a linear operator

Operator:
\[
D = \frac{d}{dt}
\]

Linearity:
\[
D[af+bg] = aD[f] + bD[g]
\]

Eigenfunction equation:
\[
\frac{df}{dt} = \lambda f
\]

Solution:
\[
f(t)=Ae^{\lambda t}
\]

Useful facts:

- time translation \(f(t-\tau)=Ae^{\lambda(t-\tau)}=e^{-\lambda\tau}f(t)\), still an eigenfunction
- time reversal \(f(-t)=Ae^{-\lambda t}\), an eigenfunction of \(D\) with eigenvalue \(-\lambda\)

---

## 1.4 Second-order linear ODE with constant coefficients

General form:
\[
A\ddot x + B\dot x + Cx = F(t)
\]

Homogeneous equation:
\[
A\ddot x + B\dot x + Cx = 0
\]

Characteristic equation:
\[
Ar^2 + Br + C = 0
\]

Roots:
\[
r = \frac{-B \pm \sqrt{B^2-4AC}}{2A}
\]

Cases:

### Distinct real roots
\[
x_h(t)=c_1 e^{r_1 t}+c_2 e^{r_2 t}
\]

### Repeated root \(r\)
\[
x_h(t)=(c_1+c_2 t)e^{rt}
\]

### Complex roots \(r=\alpha\pm i\beta\)
\[
x_h(t)=e^{\alpha t}(c_1\cos\beta t+c_2\sin\beta t)
\]

---

## 1.5 Simple harmonic oscillator (SHO)

Equation:
\[
\ddot x+\omega_0^2 x=0
\]

Equivalent operator form:
\[
Lx = \left(\frac{d^2}{dt^2}+\omega_0^2\right)x = 0
\]

Trigonometric basis:
\[
x(t)=A\cos(\omega_0 t)+B\sin(\omega_0 t)
\]

Complex exponential basis:
\[
x(t)=C_+ e^{i\omega_0 t}+C_- e^{-i\omega_0 t}
\]

Euler identity:
\[
e^{i\phi}=\cos\phi+i\sin\phi
\]

Relations between bases:
\[
A=C_+ + C_-, \qquad B=i(C_+ - C_-)
\]

---

## 1.6 Damped harmonic oscillator

Standard form:
\[
\ddot x+2\beta \dot x+\omega_0^2 x = 0
\]

Characteristic equation:
\[
r^2+2\beta r+\omega_0^2=0
\]

### Underdamped
\[
\beta<\omega_0
\]
\[
x(t)=e^{-\beta t}(A\cos\omega_d t + B\sin\omega_d t)
\]
with
\[
\omega_d=\sqrt{\omega_0^2-\beta^2}
\]

### Critically damped
\[
\beta=\omega_0
\]
\[
x(t)=(A+Bt)e^{-\omega_0 t}
\]

### Overdamped
\[
\beta>\omega_0
\]
\[
x(t)=A e^{r_+ t}+B e^{r_- t}
\]

Asymptotically for positive damping:
\[
x(t)\to 0 \quad \text{as } t\to\infty
\]

---

## 1.7 Critical damping in an RLC-type equation

Equation:
\[
L\ddot q + R\dot q + \frac{1}{C}q = 0
\]

Characteristic equation:
\[
Lr^2 + Rr + \frac{1}{C}=0
\]

Critical damping condition:
\[
R^2 = \frac{4L}{C}
\]

Repeated root:
\[
r = -\frac{R}{2L}
\]

Solution:
\[
q(t)=(A+Bt)e^{-Rt/(2L)}
\]

---

## 1.8 Forced oscillator

Equation:
\[
\ddot x + \omega_0^2 x = \frac{F(t)}{m}
\]

General solution:
\[
x(t)=x_h(t)+x_p(t)
\]

---

## 1.9 Fourier transform convention

Convention used in course:
\[
x(t)=\int_{-\infty}^{\infty}\frac{d\omega}{2\pi}\,\tilde x(\omega)e^{i\omega t}
\]

Then
\[
\frac{dx}{dt}\leftrightarrow i\omega \tilde x(\omega), \qquad
\frac{d^2x}{dt^2}\leftrightarrow -\omega^2 \tilde x(\omega)
\]

For the forced SHO:
\[
(-\omega^2+\omega_0^2)\tilde x(\omega)=\frac{\tilde F(\omega)}{m}
\]

So
\[
\tilde x(\omega)=\frac{\tilde F(\omega)}{m(\omega_0^2-\omega^2)}
\]

Hence
\[
x_p(t)=\int_{-\infty}^{\infty}\frac{d\omega}{2\pi}\,
\frac{\tilde F(\omega)}{m(\omega_0^2-\omega^2)}e^{i\omega t}
\]

---

## 1.10 Green's function for linear ODE

For
\[
Lx(t)=F(t)
\]

A Green's function \(G(t,t')\) satisfies
\[
L\,G(t,t')=\delta(t-t')
\]

Then
\[
x(t)=\int_{-\infty}^{\infty}dt'\,G(t,t')F(t')
\]

For the SHO operator:
\[
\left(\frac{d^2}{dt^2}+\omega_0^2\right)G(t,t')=\delta(t-t')
\]

The precise \(G\) depends on boundary/causal conditions.

---

## 1.11 Dirac delta impulse

If forcing is impulsive:
\[
F(t)=I\,\delta(t-t_0)
\]

Then
\[
x(t)=I\,G(t,t_0)
\]

Interpretation:
the Green's function is the system's impulse response.

---

# 2. Rotations, Coordinates, and Kinematics

## 2.1 Rotation matrices

A rotation matrix \(R\in SO(N)\) satisfies:
\[
R^T R = I, \qquad \det R=+1
\]

---

## 2.2 2D rotation matrix

Counterclockwise rotation by angle \(\theta\):
\[
R(\theta)=
\begin{pmatrix}
\cos\theta & -\sin\theta\\
\sin\theta & \cos\theta
\end{pmatrix}
\]

Transformation:
\[
\begin{pmatrix}x'\\y'\end{pmatrix}
=
R(\theta)
\begin{pmatrix}x\\y\end{pmatrix}
\]

Checks:
\[
R^TR=I, \qquad \det R = 1
\]

---

## 2.3 3D rotations about coordinate axes

Rotation about \(x\)-axis:
\[
R_x(\phi)=
\begin{pmatrix}
1&0&0\\
0&\cos\phi&-\sin\phi\\
0&\sin\phi&\cos\phi
\end{pmatrix}
\]

Rotation about \(y\)-axis:
\[
R_y(\phi)=
\begin{pmatrix}
\cos\phi&0&\sin\phi\\
0&1&0\\
-\sin\phi&0&\cos\phi
\end{pmatrix}
\]

Rotation about \(z\)-axis:
\[
R_z(\phi)=
\begin{pmatrix}
\cos\phi&-\sin\phi&0\\
\sin\phi&\cos\phi&0\\
0&0&1
\end{pmatrix}
\]

---

## 2.4 Spherical coordinates

Coordinate map:
\[
x=r\sin\theta\cos\phi,\qquad
y=r\sin\theta\sin\phi,\qquad
z=r\cos\theta
\]

Velocity-squared:
\[
v^2=\dot r^2 + r^2\dot\theta^2 + r^2\sin^2\theta\,\dot\phi^2
\]

Kinetic energy:
\[
T=\frac12 m\left(\dot r^2 + r^2\dot\theta^2 + r^2\sin^2\theta\,\dot\phi^2\right)
\]

Metric form:
\[
T=\frac12 m\,\dot{\mathbf q}^T G \dot{\mathbf q}
\]
with
\[
\dot{\mathbf q}=
\begin{pmatrix}
\dot r\\ \dot\theta\\ \dot\phi
\end{pmatrix}
\]
and
\[
G=
\begin{pmatrix}
1&0&0\\
0&r^2&0\\
0&0&r^2\sin^2\theta
\end{pmatrix}
\]

Metric tensor dimension here: \(3\times 3\)

---

## 2.5 Constrained motion on a plane curve \(y=f(x)\)

Coordinates:
\[
(x,y)=(x,f(x))
\]

Velocity:
\[
\dot y=f'(x)\dot x
\]

Speed-squared:
\[
v^2 = \dot x^2 + \dot y^2 = \left(1+[f'(x)]^2\right)\dot x^2
\]

Kinetic energy:
\[
T=\frac12 m\left(1+[f'(x)]^2\right)\dot x^2
\]

So the induced 1D metric is:
\[
g(x)=1+[f'(x)]^2
\]

Metric tensor dimension here: \(1\times 1\)

---

## 2.6 Spherical-coordinate acceleration (standard result)

Useful standard decomposition:
\[
\mathbf a =
(\ddot r-r\dot\theta^2-r\sin^2\theta\,\dot\phi^2)\,\hat{\mathbf r}
+
(r\ddot\theta+2\dot r\dot\theta-r\sin\theta\cos\theta\,\dot\phi^2)\,\hat{\boldsymbol\theta}
+
(r\sin\theta\,\ddot\phi+2\dot r\sin\theta\,\dot\phi+2r\cos\theta\,\dot\theta\dot\phi)\,\hat{\boldsymbol\phi}
\]

This is essential for Newtonian formulations in spherical coordinates.

---

# 3. Metric Tensors and Geometric Mechanics

## 3.1 Metric from kinetic energy

In generalized coordinates \(q^i\),
\[
T=\frac12 g_{ij}(q)\dot q^i \dot q^j
\]

Interpretation:

- \(g_{ij}\) is the metric tensor on configuration space
- it encodes geometry induced by coordinates and constraints
- free motion follows geodesics of this metric

---

## 3.2 Inverse metric

Defined by
\[
g^{ik}g_{kj}=\delta^i{}_j
\]

Use inverse metric to raise indices.

---

## 3.3 Geodesic Lagrangian

For free motion:
\[
L=\frac12 g_{ij}(x)\dot x^i\dot x^j
\]

Euler-Lagrange equations yield:
\[
g_{kj}\ddot x^j + \left(\frac{\partial g_{kj}}{\partial x^\ell}
-\frac12\frac{\partial g_{j\ell}}{\partial x^k}\right)\dot x^\ell \dot x^j = 0
\]

Equivalent standard form:
\[
\ddot x^m + \Gamma^m{}_{j\ell}\dot x^j\dot x^\ell = 0
\]

---

## 3.4 Christoffel symbols

\[
\Gamma^m{}_{j\ell}
=
\frac12 g^{mn}
\left(
\frac{\partial g_{nj}}{\partial x^\ell}
+
\frac{\partial g_{n\ell}}{\partial x^j}
-
\frac{\partial g_{j\ell}}{\partial x^n}
\right)
\]

Interpretation:
they encode how coordinates curve, not a force by themselves.

---

## 3.5 Great circles on a sphere

For a sphere of fixed radius \(R\),
\[
ds^2 = R^2 d\theta^2 + R^2\sin^2\theta\,d\phi^2
\]

Metric:
\[
g=
\begin{pmatrix}
R^2 & 0\\
0 & R^2\sin^2\theta
\end{pmatrix}
\]

Geodesics of the sphere are great circles.

---

# 4. Vector Algebra, Index Notation, and Vector Calculus

## 4.1 Einstein summation convention

Repeated upper/lower or repeated dummy indices are summed.

Example:
\[
a_i b_i = \sum_i a_i b_i
\]

---

## 4.2 Kronecker delta

\[
\delta_{ij}=
\begin{cases}
1 & i=j\\
0 & i\ne j
\end{cases}
\]

Acts as identity tensor:
\[
\delta_{ij} a_j = a_i
\]

---

## 4.3 Levi-Civita symbol in 3D

\[
\varepsilon_{ijk}=
\begin{cases}
+1 & \text{even permutation of }(123)\\
-1 & \text{odd permutation of }(123)\\
0 & \text{if any indices repeat}
\end{cases}
\]

Cross product:
\[
(\mathbf u\times \mathbf v)_i = \varepsilon_{ijk}u_j v_k
\]

---

## 4.4 FSOI identity

Useful contraction:
\[
\varepsilon_{ijk}\varepsilon_{lmk}
=
\delta_{il}\delta_{jm}-\delta_{im}\delta_{jl}
\]

This is the core identity behind many vector identities.

---

## 4.5 BAC-CAB rule

\[
\mathbf A\times (\mathbf B\times \mathbf C)
=
(\mathbf A\cdot \mathbf C)\mathbf B
-
(\mathbf A\cdot \mathbf B)\mathbf C
\]

Equivalent common ordering:
\[
\mathbf A\times (\mathbf B\times \mathbf C)
=
(\mathbf A\cdot \mathbf C)\mathbf B
-
(\mathbf A\cdot \mathbf B)\mathbf C
\]

---

## 4.6 Basic differential operators

Gradient of scalar \(\phi\):
\[
(\nabla \phi)_i = \partial_i \phi
\]

Divergence of vector \(\mathbf v\):
\[
\nabla\cdot \mathbf v = \partial_i v_i
\]

Curl of vector \(\mathbf v\):
\[
(\nabla\times \mathbf v)_i = \varepsilon_{ijk}\partial_j v_k
\]

Laplacian:
\[
\nabla^2 \phi = \partial_i\partial_i \phi
\]

---

## 4.7 Key vector calculus identities

### Curl of a gradient
\[
\nabla\times(\nabla\phi)=0
\]

### Curl of a cross product
\[
\nabla\times(\mathbf v\times \mathbf w)
=
(\mathbf w\cdot \nabla)\mathbf v
+
(\nabla\cdot \mathbf w)\mathbf v
-
(\nabla\cdot \mathbf v)\mathbf w
-
(\mathbf v\cdot \nabla)\mathbf w
\]

### Double curl identity
\[
\nabla\times(\nabla\times \mathbf v)
=
\nabla(\nabla\cdot \mathbf v)-\nabla^2\mathbf v
\]

---

# 5. Newtonian Dynamics, Potentials, and Central Forces

## 5.1 Newton's second law

\[
m\mathbf a = \mathbf F
\]

If force derives from a potential:
\[
\mathbf F = -\nabla V
\]

---

## 5.2 Common potential energies

### Uniform gravity near Earth's surface
\[
V(z)=mgz
\]

### Hooke's law spring
\[
V(x)=\frac12 kx^2
\]

### Newtonian gravitational attraction
\[
V(r)=-\frac{GMm}{r}
\]

### Coulomb potential
\[
V(r)=\frac{kq_1q_2}{r}
\]

---

## 5.3 2D isotropic oscillator

Force:
\[
\mathbf F = -k\mathbf r
\]

Potential:
\[
V(r)=\frac12 kr^2
\]

Equations:
\[
m\ddot x = -kx,\qquad m\ddot y = -ky
\]

Frequency:
\[
\omega=\sqrt{\frac{k}{m}}
\]

Trajectory depends on initial conditions; for generic phase differences it is an ellipse.

---

## 5.4 Central force motion

A central force has form:
\[
\mathbf F = F(r)\hat{\mathbf r}
\]

Angular momentum conserved:
\[
\mathbf L = \mathbf r\times m\mathbf v
\]

Motion confined to a plane.

Use polar coordinates in that plane:
\[
T=\frac12 m(\dot r^2+r^2\dot\theta^2)
\]

Angular momentum:
\[
\ell = mr^2\dot\theta
\]

Effective potential:
\[
V_{\text{eff}}(r)=V(r)+\frac{\ell^2}{2mr^2}
\]

Radial equation:
\[
\frac12 m\dot r^2 + V_{\text{eff}}(r)=E
\]

This is one of the most important templates in the course.

---

## 5.5 Binet equation

Let
\[
u(\theta)=\frac1r
\]

Then for a central force \(F(r)\),
\[
\frac{d^2u}{d\theta^2}+u = -\frac{m}{\ell^2u^2}F\!\left(\frac1u\right)
\]

For inverse-square law \(F(r)=-k/r^2\):
\[
u''+u=\frac{mk}{\ell^2}
\]

Solution gives conics.

---

## 5.6 Kepler orbit form

For inverse-square attraction:
\[
r(\theta)=\frac{p}{1+e\cos(\theta-\theta_0)}
\]

with
\[
p=\frac{\ell^2}{mk}
\]

Interpretation:

- \(0\le e<1\): ellipse
- \(e=1\): parabola
- \(e>1\): hyperbola

---

## 5.7 Small oscillation frequency near equilibrium

If
\[
V'(q_0)=0
\]
and \(V''(q_0)>0\), then near equilibrium:
\[
V(q)\approx V(q_0)+\frac12 V''(q_0)(q-q_0)^2
\]

If kinetic term is \(\frac12 m\dot q^2\), then
\[
\omega^2=\frac{V''(q_0)}{m}
\]

This method appears constantly.

---

# 6. Scattering Essentials

## 6.1 Scattering angle and impact parameter

In central-force scattering, the particle comes in from infinity with impact parameter \(b\), is deflected, and emerges with scattering angle \(\theta\).

The geometry of the orbit determines \(b(\theta)\) or \(\theta(b)\).

---

## 6.2 Differential cross section

For central-force scattering:
\[
\frac{d\sigma}{d\Omega}
=
\frac{b}{\sin\theta}\left|\frac{db}{d\theta}\right|
\]

Interpretation:

- large \(d\sigma/d\Omega\): many trajectories scattered into that solid angle
- zero \(d\sigma/d\Omega\): no scattering into that direction
- maximum: strongest angular concentration of outgoing trajectories

---

# 7. Multipole and Inverse-Distance Expansion

For \(r\gg r'\):
\[
\frac1{|\mathbf r-\mathbf r'|}
=
\sum_{\ell=0}^\infty \frac{r'^\ell}{r^{\ell+1}}P_\ell(\hat{\mathbf r}\cdot \hat{\mathbf r}')
\]

First few Legendre polynomials:
\[
P_0(x)=1,\qquad P_1(x)=x,\qquad P_2(x)=\frac12(3x^2-1)
\]

Interpretation:

- monopole term: \(\ell=0\)
- dipole term: \(\ell=1\)
- quadrupole term: \(\ell=2\)

---

# 8. Calculus of Variations

## 8.1 Functional

A functional maps a function to a number:
\[
J[f] = \int_a^b L(x,f,f')\,dx
\]

---

## 8.2 Functional derivative (pragmatic delta definition)

\[
\frac{\delta F[\rho(x)]}{\delta \rho(y)}
=
\lim_{\varepsilon\to 0}
\frac{F[\rho(x)+\varepsilon\delta(x-y)]-F[\rho(x)]}{\varepsilon}
\]

This is operationally useful but can hide boundary subtleties.

---

## 8.3 Euler-Lagrange equation

For
\[
J[f]=\int_a^b L(x,f,f')\,dx
\]

Stationarity gives:
\[
\frac{\partial L}{\partial f}
-
\frac{d}{dx}\left(\frac{\partial L}{\partial f'}\right)=0
\]

This is one of the central formulas of the course.

---

## 8.4 Several coordinates

For
\[
L(q_i,\dot q_i,t),\qquad i=1,\dots,N
\]

Euler-Lagrange equations:
\[
\frac{d}{dt}\left(\frac{\partial L}{\partial \dot q_i}\right)
-
\frac{\partial L}{\partial q_i}=0,
\qquad i=1,\dots,N
\]

There are \(N\) equations.

---

## 8.5 Higher-order Euler-Lagrange

If
\[
L=L(q_i,\dot q_i,\ddot q_i,t)
\]

then
\[
\frac{d^2}{dt^2}\left(\frac{\partial L}{\partial \ddot q_i}\right)
-
\frac{d}{dt}\left(\frac{\partial L}{\partial \dot q_i}\right)
+
\frac{\partial L}{\partial q_i}=0
\]

---

## 8.6 Straight line from minimizing arc length

Length functional:
\[
\mathcal L = \int_a^b \sqrt{1+y'^2}\,dx
\]

Euler-Lagrange implies:
\[
y''=0
\]

Hence
\[
y(x)=ax+b
\]

So the shortest path in a plane is a straight line.

---

## 8.7 Surface of revolution area functional

For a curve \(y(x)\) rotated about the \(x\)-axis:
\[
S = 2\pi\int_{x_1}^{x_2} y\sqrt{1+y'^2}\,dx
\]

This is the variational starting point for minimal surfaces of revolution.

---

## 8.8 Useful functional derivatives

### Identity functional
If \(F[\rho]=\rho(x)\), then
\[
\frac{\delta \rho(x)}{\delta \rho(y)}=\delta(x-y)
\]

### Shannon entropy
\[
H[p]=-\int p(x)\log p(x)\,dx
\]
Then
\[
\frac{\delta H}{\delta p(y)} = -\big(\log p(y)+1\big)
\]

### Exponential functional
\[
F[\phi] = e^{\int \phi(x)g(x)\,dx}
\]
Then
\[
\frac{\delta F}{\delta \phi(y)} = g(y)e^{\int \phi(x)g(x)\,dx}
\]

### Quadratic derivative functional
\[
S[u]=\int \frac12 (u')^2\,dx
\]
Then
\[
\frac{\delta S}{\delta u} = -u''
\]
assuming boundary terms vanish appropriately.

---

# 9. Lagrangian Mechanics

## 9.1 Lagrangian

\[
L(q_i,\dot q_i,t)=T-V
\]

Equations of motion:
\[
\frac{d}{dt}\left(\frac{\partial L}{\partial \dot q_i}\right)-\frac{\partial L}{\partial q_i}=0
\]

---

## 9.2 Generalized momentum

\[
p_i = \frac{\partial L}{\partial \dot q_i}
\]

If coordinate \(q_i\) is cyclic:
\[
\frac{\partial L}{\partial q_i}=0
\]
then
\[
p_i = \text{constant}
\]

---

## 9.3 Energy function / Hamiltonian in simple mechanical cases

If \(L=T-V\) and \(T\) is quadratic in velocities with no explicit time dependence, then
\[
H = \sum_i p_i\dot q_i - L
\]
often equals total energy:
\[
H=T+V
\]

---

## 9.4 Damped oscillator from Caldirola-Kanai-type Lagrangian

Given
\[
L = e^{\gamma t}\left(\frac12 m\dot q^2 - \frac12 kq^2\right)
\]

Euler-Lagrange gives
\[
m\ddot q + \gamma m \dot q + kq = 0
\]

Interpretation:
a damped oscillator can be encoded via explicit time dependence in the Lagrangian.

If the exponential is \(e^{2\gamma t}\), the damping coefficient changes accordingly:
\[
m\ddot q + 2\gamma m \dot q + kq = 0
\]

Always check the exact prefactor used in the problem.

---

## 9.5 Rayleigh dissipation function

For linear drag:
\[
\mathcal F = \frac12 c \dot x^2
\]

Modified Euler-Lagrange equation:
\[
\frac{d}{dt}\left(\frac{\partial L}{\partial \dot q_i}\right)-\frac{\partial L}{\partial q_i}
=
-\frac{\partial \mathcal F}{\partial \dot q_i}
\]

For SHO:
\[
L=\frac12 m\dot x^2-\frac12 kx^2,\qquad
\mathcal F=\frac12 c\dot x^2
\]

Equation of motion:
\[
m\ddot x + c\dot x + kx = 0
\]

---

## 9.6 Standard workflow for a constrained mechanics problem

1. Choose generalized coordinates \(q_i\)
2. Express Cartesian coordinates in terms of \(q_i\)
3. Differentiate to get velocities
4. Compute kinetic energy \(T\)
5. Compute potential energy \(V\)
6. Form \(L=T-V\)
7. Apply Euler-Lagrange equations
8. Identify cyclic coordinates / conserved quantities
9. Solve or linearize near equilibrium

This is the most important exam template.

---

# 10. Hamiltonian Mechanics

## 10.1 Legendre transform

Starting with \(L(q_i,\dot q_i,t)\), define
\[
p_i=\frac{\partial L}{\partial \dot q_i}
\]

Hamiltonian:
\[
H(q_i,p_i,t)=\sum_i p_i\dot q_i - L
\]
with velocities expressed in terms of \((q,p,t)\).

---

## 10.2 Hamilton's equations

\[
\dot q_i = \frac{\partial H}{\partial p_i},
\qquad
\dot p_i = -\frac{\partial H}{\partial q_i}
\]

These define Hamiltonian time evolution.

---

## 10.3 Observable and time evolution

A classical observable is any function
\[
F(q,p,t)
\]

Its time derivative under Hamiltonian evolution:
\[
\frac{dF}{dt} = \{F,H\} + \frac{\partial F}{\partial t}
\]

---

## 10.4 Poisson bracket

\[
\{F,G\}
=
\sum_i
\left(
\frac{\partial F}{\partial q_i}\frac{\partial G}{\partial p_i}
-
\frac{\partial F}{\partial p_i}\frac{\partial G}{\partial q_i}
\right)
\]

Basic canonical bracket:
\[
\{q_i,p_j\}=\delta_{ij}
\]

In 1D:
\[
\{x,p\}=1
\]

---

## 10.5 Conservation criterion

An observable \(F\) is conserved if:
\[
\frac{dF}{dt}=0
\]

So if \(\partial F/\partial t=0\), then conservation requires:
\[
\{F,H\}=0
\]

---

## 10.6 Jacobi identity

\[
\{f,\{g,h\}\}+\{g,\{h,f\}\}+\{h,\{f,g\}\}=0
\]

This is a defining algebraic property of Poisson brackets.

---

## 10.7 Phase space volume

For an unconstrained \(n\)-degree-of-freedom system:
\[
dV = dq_1\cdots dq_n\,dp_1\cdots dp_n
\]

Liouville's theorem:
Hamiltonian flow preserves phase-space volume.

---

## 10.8 Liouville theorem statement

Under Hamiltonian evolution,
\[
\frac{d}{dt}(dq_1\cdots dq_n\,dp_1\cdots dp_n)=0
\]

Equivalent intuition:
Hamiltonian phase flow is incompressible.

This generally fails for dissipative dynamics.

---

# 11. Symmetry, Angular Momentum, and Poisson Algebra

## 11.1 Angular momentum

Vector form:
\[
\mathbf L = \mathbf r\times \mathbf p
\]

Components:
\[
L_1=x_2p_3-x_3p_2,\quad
L_2=x_3p_1-x_1p_3,\quad
L_3=x_1p_2-x_2p_1
\]

Or compactly:
\[
L_i=\varepsilon_{ijk}x_j p_k
\]

---

## 11.2 Angular momentum Poisson algebra

\[
\{L_i,L_j\}=\varepsilon_{ijk}L_k
\]

This is the classical \(so(3)\) algebra.

Also:
\[
\{L^2,L_i\}=0
\]

with
\[
L^2=L_iL_i
\]

---

## 11.3 Runge-Lenz vector (inverse-square law)

For Kepler-type systems:
\[
\mathbf A = \frac1m \mathbf p\times \mathbf L - \hat{\mathbf r}
\]

Useful property:
\[
\mathbf A\cdot \mathbf L = 0
\]

Poisson bracket relations:
\[
\{L_a,A_b\}=\varepsilon_{abc}A_c
\]

\[
\{A_a,A_b\}
=
-\frac{2}{m}
\left(
\frac{p^2}{2m}-\frac1r
\right)\varepsilon_{abc}L_c
\]

For the Kepler Hamiltonian,
\[
H=\frac{p^2}{2m}-\frac1r
\]
one has
\[
\{H,\mathbf A\}=0
\]

Interpretation:
\(\mathbf A\) is conserved; it points toward periapsis and explains the extra hidden symmetry.

---

## 11.4 Modified angular momentum in a magnetic field

For a charge \(q\) in a uniform magnetic field \(B\hat z\),
canonical angular momentum need not be conserved.

A conserved modified quantity can be:
\[
J_z = xp_y - yp_x + \frac12 qB(x^2+y^2)
\]

This is a moment map associated with rotational symmetry.

---

# 12. Electromagnetic Coupling of a Particle

## 12.1 Charged particle Lagrangian

\[
L=\frac12 mv^2 + q(\mathbf A\cdot \mathbf v - \phi)
\]

Generalized momentum:
\[
\mathbf p = \frac{\partial L}{\partial \mathbf v}
= m\mathbf v + q\mathbf A
\]

Mechanical momentum:
\[
m\mathbf v = \mathbf p - q\mathbf A
\]

---

## 12.2 Electromagnetic fields from potentials

\[
\mathbf E = -\nabla \phi - \frac{\partial \mathbf A}{\partial t}
\]

\[
\mathbf B = \nabla\times \mathbf A
\]

---

## 12.3 Lorentz force law

From Euler-Lagrange:
\[
m\mathbf a = q(\mathbf E + \mathbf v\times \mathbf B)
\]

This is an important derivation template.

---

# 13. Normal Modes and Small Oscillations

## 13.1 Expansion around equilibrium

Let \(q_i=q_i^{(0)}+\eta_i\), where \(q^{(0)}\) is equilibrium.

Expand to quadratic order:
\[
T\approx \frac12 \dot{\boldsymbol\eta}^T M \dot{\boldsymbol\eta}
\]
\[
V\approx V_0 + \frac12 \boldsymbol\eta^T K \boldsymbol\eta
\]

where:

- \(M\) is the mass matrix
- \(K\) is the stiffness matrix

---

## 13.2 Linearized equations

\[
M\ddot{\boldsymbol\eta}+K\boldsymbol\eta=0
\]

Seek normal mode solutions:
\[
\boldsymbol\eta(t)=\mathbf a\,e^{i\omega t}
\]

Then
\[
(K-\omega^2 M)\mathbf a=0
\]

Nontrivial solutions require:
\[
\det(K-\omega^2 M)=0
\]

This is the master normal-mode equation.

---

## 13.3 Interpretation

For each eigenvalue \(\omega_\alpha^2\):

- \(\omega_\alpha\) is a normal frequency
- \(\mathbf a_\alpha\) is a mode shape / eigenvector

The physical motion is a superposition of modes.

---

## 13.4 1D small-oscillation shortcut

For one coordinate:
\[
L=\frac12 m\dot q^2 - V(q)
\]

Near stable equilibrium \(q_0\):
\[
\omega^2 = \frac{V''(q_0)}{m}
\]

---

# 14. Dissipation, Nonlinear Dynamics, and Phase Flow

## 14.1 Nonlinear superposition failure

For nonlinear equations, if \(x_1\) and \(x_2\) solve the equation, in general:

- \(Ax_1\) is not a solution
- \(Bx_2\) is not a solution
- \(x_1+x_2\) is not a solution

Superposition is a special property of linear equations.

---

## 14.2 Damped phase flow

A damped oscillator such as
\[
m\ddot x + c\dot x + kx = 0
\]
does not preserve phase-space area.

Interpretation:
dissipation causes trajectories to spiral into attractors or fixed points.

Contrast:
Hamiltonian systems preserve phase-space volume.

---

## 14.3 Driven damped nonlinear oscillator (pendulum-type)

A common nonlinear model is
\[
\ddot y + 2b\dot y + \omega_0^2 \sin y = g\omega_0^2 \cos(\omega t)
\]

Key concepts:

- nonlinear restoring force through \(\sin y\)
- drive frequency \(\omega\)
- damping coefficient \(b\)
- possible long-time periodic attractors
- strong dependence on parameters
- initial-condition sensitivity can appear in more nonlinear regimes

---

## 14.4 Bifurcation idea

Equilibria can change character as a parameter varies.

For a rotating-hoop style problem, when a control parameter crosses a critical value:

- one equilibrium can lose stability
- two new equilibria can emerge symmetrically

This is a bifurcation.

---

## 14.5 Rotating hoop equilibrium condition structure

For the bead on a rotating hoop, equilibrium comes from balancing gravity and centrifugal effects.

Typical critical condition:
\[
\omega_c^2 = \frac{g}{R}
\]

This is one of the explicit qualitative formulas highlighted by the final exam.

---

## 14.6 Bateman oscillator idea

A doubled Lagrangian system can encode damping in one subsystem and anti-damping in another, while the total Hamiltonian remains conserved.

Important conceptual lesson:
an open-looking subsystem may arise from a larger closed conservative system.

---

# 15. Relativity Review

## 15.1 Lorentz factor

\[
\gamma = \frac{1}{\sqrt{1-v^2/c^2}}
\]

---

## 15.2 Relativistic momentum

\[
\mathbf p = \gamma m \mathbf v
\]

---

## 15.3 Relativistic kinetic energy

\[
T=(\gamma-1)mc^2
\]

Total energy:
\[
E=\gamma mc^2
\]

Rest energy:
\[
E_0=mc^2
\]

Energy-momentum relation:
\[
E^2 = p^2c^2 + m^2c^4
\]

---

## 15.4 Nonrelativistic expansion

For \(v\ll c\),
\[
\gamma \approx 1+\frac12\frac{v^2}{c^2}+\frac38\frac{v^4}{c^4}+\cdots
\]

So
\[
T=(\gamma-1)mc^2
\approx
\frac12 mv^2 + \frac38 m\frac{v^4}{c^2}+\cdots
\]

First relativistic correction to Newtonian kinetic energy:
\[
\frac38 m\frac{v^4}{c^2}
\]

---

## 15.5 Time dilation

If \(\Delta \tau\) is proper time:
\[
\Delta t = \gamma \Delta \tau
\]

Moving clocks run slow relative to the lab frame.

---

# 16. Fourier Series, Heat Equation, and PDE Methods

## 16.1 Heat equation

\[
\frac{\partial T}{\partial t} = \alpha \frac{\partial^2 T}{\partial x^2}
\]

---

## 16.2 Separation of variables

Assume
\[
T(x,t)=X(x)\Phi(t)
\]

This reduces the PDE to ODEs after dividing by \(X\Phi\).

---

## 16.3 Neumann boundary conditions

Insulated ends:
\[
\frac{\partial T}{\partial x}(0,t)=0,\qquad
\frac{\partial T}{\partial x}(L,t)=0
\]

The natural basis is cosine modes:
\[
\cos\left(\frac{n\pi x}{L}\right)
\]

General series form:
\[
T(x,t)=A_0 + \sum_{n=1}^\infty A_n \cos\left(\frac{n\pi x}{L}\right)
e^{-\alpha (n\pi/L)^2 t}
\]

Interpretation of \(A_0\):
the spatial average / conserved mean temperature mode.

---

## 16.4 Orthogonality identities

### Sine-sine
\[
\int_0^L \sin\left(\frac{n\pi x}{L}\right)\sin\left(\frac{m\pi x}{L}\right)\,dx
=
\frac{L}{2}\delta_{nm}
\]

for positive integers \(m,n\).

### Cosine-cosine
\[
\int_0^L \cos\left(\frac{n\pi x}{L}\right)\cos\left(\frac{m\pi x}{L}\right)\,dx
=
\begin{cases}
L & n=m=0\\
\frac{L}{2}\delta_{nm} & n,m\neq 0
\end{cases}
\]

### Sine-cosine on symmetric interval
\[
\int_{-L}^{L}
\sin\left(\frac{n\pi x}{L}\right)\cos\left(\frac{m\pi x}{L}\right)\,dx = 0
\]

---

## 16.5 Fourier coefficients (cosine series)

If
\[
f(x)=A_0+\sum_{n=1}^\infty A_n \cos\left(\frac{n\pi x}{L}\right)
\]

then
\[
A_0 = \frac1L \int_0^L f(x)\,dx
\]

\[
A_n = \frac{2}{L}\int_0^L f(x)\cos\left(\frac{n\pi x}{L}\right)\,dx,
\qquad n\ge 1
\]

---

## 16.6 Influence function / Green's function form for heat equation

A solution can be written as
\[
u(x,t)=\int_0^L f(x_0)\,I(x,x_0,t)\,dx_0
\]

where \(I(x,x_0,t)\) is the influence function / Green's function consistent with the PDE and boundary conditions.

For a Green's function \(G\), the defining PDE is analogous to:
\[
\left(\partial_t - \alpha \partial_x^2\right)G = \delta(x-x_0)\delta(t-t_0)
\]

subject to the relevant boundary conditions.

---

# 17. Classical Field Theory

## 17.1 Field action

For a scalar field \(\phi(\mathbf x,t)\):
\[
S[\phi]=\int dt\,d^3x\, \mathcal L(\phi,\partial_\mu\phi)
\]

where
\[
\partial_\mu = (\partial_t,\nabla)
\]

---

## 17.2 Field Euler-Lagrange equations

\[
\partial_\mu\left(\frac{\partial \mathcal L}{\partial(\partial_\mu\phi)}\right)
-
\frac{\partial \mathcal L}{\partial \phi}=0
\]

This is the field-theory analogue of the particle Euler-Lagrange equation.

---

## 17.3 Vector field Euler-Lagrange equations

If fields are components \(A_\nu\), then for each component:
\[
\partial_\mu\left(\frac{\partial \mathcal L}{\partial(\partial_\mu A_\nu)}\right)
-
\frac{\partial \mathcal L}{\partial A_\nu}=0
\]

There is one equation for each component.

---

## 17.4 Scalar wave-type action

\[
S[\phi]
=
\int d^3x\,dt
\left[
\frac12 (\partial_t\phi)^2
-
\frac12 c(\mathbf x)^2(\nabla\phi)^2
-
V(\phi)
\right]
\]

Field equation:
\[
\partial_t^2\phi - \nabla\cdot\big(c(\mathbf x)^2\nabla\phi\big)+V'(\phi)=0
\]

If \(c\) is constant:
\[
\partial_t^2\phi - c^2\nabla^2\phi + V'(\phi)=0
\]

---

## 17.5 Canonical momentum density

\[
\pi(t,\mathbf x)=\frac{\partial \mathcal L}{\partial(\partial_t\phi)}
\]

For the scalar action above:
\[
\pi=\partial_t\phi
\]

---

## 17.6 Hamiltonian density

Legendre transform:
\[
\mathcal H = \pi\,\partial_t\phi - \mathcal L
\]

For the scalar field above:
\[
\mathcal H
=
\frac12 \pi^2
+
\frac12 c(\mathbf x)^2(\nabla\phi)^2
+
V(\phi)
\]

Hamiltonian:
\[
H(t)=\int d^3x\,\mathcal H
\]

Interpretation:
the gradient term acts like an additional potential-energy density.

---

# 18. Maxwell Theory from a Lagrangian

## 18.1 Electromagnetic potential and field tensor

\[
A_\mu = (\phi,\mathbf A)
\]

\[
F_{\mu\nu}=\partial_\mu A_\nu - \partial_\nu A_\mu
\]

Relations to fields:
\[
E_i = F_{0i}
\]
\[
B_i = -\frac12 \varepsilon_{ijk}F_{jk}
\]

---

## 18.2 Electromagnetic Lagrangian density

\[
\mathcal L = -\frac14 F_{\mu\nu}F^{\mu\nu}
\]

Useful identity:
\[
F_{\mu\nu}F^{\mu\nu}=2(B^2-E^2)
\]

So \(\mathcal L\) is proportional to \(E^2-B^2\), up to convention/sign details.

---

## 18.3 Maxwell equations from the action

Euler-Lagrange gives:
\[
\partial_\mu F^{\mu\nu}=0
\]

In vector form for vacuum:
\[
\nabla\cdot \mathbf E = 0
\]

\[
\nabla\times \mathbf B - \frac{1}{c^2}\frac{\partial \mathbf E}{\partial t}=0
\]

The other pair comes from the Bianchi identity / antisymmetry structure:
\[
\partial_\alpha F_{\beta\gamma}
+
\partial_\beta F_{\gamma\alpha}
+
\partial_\gamma F_{\alpha\beta}=0
\]

---

## 18.4 Coupling to matter

A standard source coupling term is
\[
\mathcal L_{\text{int}} = -J^\mu A_\mu
\]

For a point particle, the analogous coupling in the particle Lagrangian is
\[
q(\mathbf A\cdot \mathbf v - \phi)
\]

With sources, field equations become
\[
\partial_\mu F^{\mu\nu}=J^\nu
\]
up to unit conventions.

---

# 19. Continuum and Field-Theory Structural Analogies

## 19.1 Particle vs field dictionary

### Particle mechanics
\[
L(q,\dot q,t)
\]

### Field theory
\[
\mathcal L(\phi,\partial_\mu \phi,x)
\]

### Particle momentum
\[
p=\frac{\partial L}{\partial \dot q}
\]

### Field momentum density
\[
\pi = \frac{\partial \mathcal L}{\partial(\partial_t\phi)}
\]

### Particle Hamiltonian
\[
H=p\dot q-L
\]

### Field Hamiltonian
\[
H=\int d^3x\,(\pi\partial_t\phi-\mathcal L)
\]

This analogy is worth memorizing.

---

# 20. High-Value Problem-Solving Templates

## 20.1 ODE classification template

Given a differential equation:

1. Determine order
2. Determine linear vs nonlinear
3. Determine homogeneous vs nonhomogeneous
4. If linear with constant coefficients, solve characteristic equation
5. If first-order linear, use integrating factor
6. If forced and linear, consider Fourier or Green's function methods

---

## 20.2 Lagrangian setup template

For a mechanical system:

1. choose generalized coordinates \(q_i\)
2. write Cartesian coordinates in terms of \(q_i\)
3. compute velocities
4. compute \(T\)
5. compute \(V\)
6. form \(L=T-V\)
7. derive Euler-Lagrange equations
8. identify cyclic coordinates and conserved momenta
9. inspect equilibria
10. linearize near equilibrium if needed

---

## 20.3 Small-oscillation template

1. find equilibrium \(q_0\) from \(V'(q_0)=0\)
2. expand \(V\) to quadratic order
3. compute \(M\) and \(K\)
4. solve
   \[
   (K-\omega^2M)\mathbf a=0
   \]
5. interpret eigenvectors as mode shapes

---

## 20.4 Hamiltonian template

1. compute canonical momenta \(p_i\)
2. invert to express \(\dot q_i\) in terms of \(q,p\)
3. construct
   \[
   H=\sum_i p_i\dot q_i-L
   \]
4. derive Hamilton's equations
5. compute Poisson brackets to test conservation

---

## 20.5 Geodesic / metric template

1. write constraint-adapted coordinates
2. compute \(ds^2\) or \(T\)
3. read off \(g_{ij}\)
4. compute Christoffels if needed
5. use
   \[
   \ddot x^m+\Gamma^m{}_{j\ell}\dot x^j\dot x^\ell=0
   \]

---

## 20.6 Field-theory template

1. write action
   \[
   S=\int d^4x\,\mathcal L
   \]
2. identify fields and derivatives
3. apply
   \[
   \partial_\mu\left(\frac{\partial \mathcal L}{\partial(\partial_\mu\phi)}\right)-\frac{\partial \mathcal L}{\partial\phi}=0
   \]
4. compute canonical momentum density
5. Legendre transform to \(\mathcal H\)
6. interpret terms physically

---

# 21. Compact Formula Recap

## Core mechanics
\[
L=T-V
\]
\[
\frac{d}{dt}\left(\frac{\partial L}{\partial \dot q_i}\right)-\frac{\partial L}{\partial q_i}=0
\]
\[
p_i=\frac{\partial L}{\partial \dot q_i}
\]
\[
H=\sum_i p_i\dot q_i-L
\]
\[
\dot q_i=\frac{\partial H}{\partial p_i},\qquad
\dot p_i=-\frac{\partial H}{\partial q_i}
\]

## Poisson bracket
\[
\{F,G\}
=
\sum_i
\left(
\frac{\partial F}{\partial q_i}\frac{\partial G}{\partial p_i}
-
\frac{\partial F}{\partial p_i}\frac{\partial G}{\partial q_i}
\right)
\]
\[
\frac{dF}{dt}=\{F,H\}+\frac{\partial F}{\partial t}
\]

## Variational calculus
\[
\frac{\partial L}{\partial f}
-
\frac{d}{dx}\left(\frac{\partial L}{\partial f'}\right)=0
\]

## Geometric mechanics
\[
T=\frac12 g_{ij}\dot q^i \dot q^j
\]
\[
\ddot x^m+\Gamma^m{}_{j\ell}\dot x^j\dot x^\ell=0
\]

## Small oscillations
\[
M\ddot{\boldsymbol\eta}+K\boldsymbol\eta=0
\]
\[
\det(K-\omega^2M)=0
\]

## ODE forcing
\[
Lx=F
\]
\[
L\,G=\delta
\]
\[
x(t)=\int G(t,t')F(t')\,dt'
\]

## Relativity
\[
\gamma=\frac1{\sqrt{1-v^2/c^2}}
\]
\[
\mathbf p=\gamma m\mathbf v
\]
\[
T=(\gamma-1)mc^2
\]
\[
E^2=p^2c^2+m^2c^4
\]

## Field theory
\[
\partial_\mu\left(\frac{\partial \mathcal L}{\partial(\partial_\mu\phi)}\right)-\frac{\partial \mathcal L}{\partial\phi}=0
\]
\[
\pi=\frac{\partial \mathcal L}{\partial(\partial_t\phi)}
\]
\[
\mathcal H=\pi\partial_t\phi-\mathcal L
\]

---

# 22. Final Memory Anchors

## The deepest structural ideas in this course

1. **Dynamics is often an operator equation**
   \[
   Lx=F
   \]
   Homogeneous solutions, kernels, forcing, Green's functions.

2. **Kinetic energy defines geometry**
   \[
   T=\frac12 g_{ij}\dot q^i\dot q^j
   \]
   Coordinates and constraints induce metrics.

3. **Variational principles unify everything**
   shortest paths, mechanics, geodesics, fields.

4. **Hamiltonian mechanics turns dynamics into geometry of phase space**
   symmetries, conservation laws, Poisson brackets, Liouville flow.

5. **Linearization near equilibrium reveals universal structure**
   small oscillations, normal modes, stability.

6. **Dissipation and nonlinearity break conservative intuition**
   attractors, phase-volume contraction, bifurcations.

7. **Analytical mechanics extends naturally to fields**
   particle mechanics is the finite-dimensional version of field theory.

---