# Statistical Mechanics I — Master Formulas

A compact reference for the recurring methods, formulas, and limiting behaviors in PH3201-style statistical mechanics.

---

# 0. Constants and notation

- Boltzmann constant:
  \[
  k_B
  \]
- Reduced Planck constant:
  \[
  \hbar
  \]
- Inverse temperature:
  \[
  \beta = \frac{1}{k_B T}
  \]
- Thermal wavelength in 3D:
  \[
  \lambda_T = \frac{h}{\sqrt{2\pi m k_B T}}
  \]
- Thermal wavelength in 2D often appears through:
  \[
  n_Q^{(2D)} = \frac{m k_B T}{2\pi \hbar^2}
  \]
- Particle density:
  \[
  n = \frac{N}{V}
  \quad\text{(3D)},\qquad
  n = \frac{N}{A}
  \quad\text{(2D)}
  \]

---

# 1. Core ensembles

## 1.1 Microcanonical ensemble
For an isolated system with fixed energy \(E\), volume \(V\), and particle number \(N\):

- Number of microstates:
  \[
  \Omega(E,V,N)
  \]
- Entropy:
  \[
  S = k_B \ln \Omega
  \]

Useful thermodynamic definitions:
\[
\frac{1}{T} = \left(\frac{\partial S}{\partial E}\right)_{V,N}
\]
\[
\frac{P}{T} = \left(\frac{\partial S}{\partial V}\right)_{E,N}
\]
\[
-\frac{\mu}{T} = \left(\frac{\partial S}{\partial N}\right)_{E,V}
\]

---

## 1.2 Canonical ensemble
For fixed \(T,V,N\):

- Partition function:
  \[
  Z = \sum_s e^{-\beta E_s}
  \]
  or for continuous states,
  \[
  Z = \int d\Gamma\, e^{-\beta H}
  \]

- Probability of microstate \(s\):
  \[
  p_s = \frac{e^{-\beta E_s}}{Z}
  \]

- Helmholtz free energy:
  \[
  F = -k_B T \ln Z
  \]

- Internal energy:
  \[
  U = \langle E\rangle = -\frac{\partial}{\partial \beta}\ln Z
  \]

- Entropy:
  \[
  S = -\left(\frac{\partial F}{\partial T}\right)_{V,N}
  \]

- Pressure:
  \[
  P = -\left(\frac{\partial F}{\partial V}\right)_{T,N}
  \]

- Heat capacity:
  \[
  C_V = \left(\frac{\partial U}{\partial T}\right)_{V,N}
  \]

- Energy fluctuation:
  \[
  \langle (\Delta E)^2\rangle = k_B T^2 C_V
  \]

---

## 1.3 Grand canonical ensemble
For fixed \(T,V,\mu\):

- Grand partition function:
  \[
  \Xi = \sum_{N=0}^{\infty} e^{\beta \mu N} Z_N
  \]

- Grand potential:
  \[
  \Omega_G = -k_B T \ln \Xi
  \]

- Mean particle number:
  \[
  \langle N\rangle
  = \frac{1}{\beta}\frac{\partial \ln \Xi}{\partial \mu}
  = -\left(\frac{\partial \Omega_G}{\partial \mu}\right)_{T,V}
  \]

- Internal energy:
  \[
  U = -\frac{\partial \ln \Xi}{\partial \beta} + \mu \langle N\rangle
  \]

- Pressure:
  \[
  P = -\frac{\Omega_G}{V}
  \quad\text{(uniform systems)}
  \]

- Entropy:
  \[
  S = -\left(\frac{\partial \Omega_G}{\partial T}\right)_{V,\mu}
  \]

Useful identity:
\[
\Omega_G = U - TS - \mu N
\]

---

# 2. Thermodynamic potentials

## 2.1 Internal energy
\[
dU = T\,dS - P\,dV + \mu\,dN
\]

## 2.2 Helmholtz free energy
\[
F = U - TS
\]
\[
dF = -S\,dT - P\,dV + \mu\,dN
\]

Hence:
\[
S = -\left(\frac{\partial F}{\partial T}\right)_{V,N}
\]
\[
P = -\left(\frac{\partial F}{\partial V}\right)_{T,N}
\]
\[
\mu = \left(\frac{\partial F}{\partial N}\right)_{T,V}
\]

## 2.3 Gibbs free energy
\[
G = U - TS + PV = \mu N
\]
for a one-component extensive system.

## 2.4 Grand potential
\[
\Omega_G = F - \mu N = U - TS - \mu N
\]
\[
d\Omega_G = -S\,dT - P\,dV - N\,d\mu
\]

---

# 3. Classical ideal gas

## 3.1 Single-particle partition function in 3D
For a particle in volume \(V\):
\[
Z_1 = \frac{V}{\lambda_T^3}
\]
where
\[
\lambda_T = \frac{h}{\sqrt{2\pi m k_B T}}
\]

## 3.2 \(N\)-particle partition function
For indistinguishable classical particles:
\[
Z_N = \frac{Z_1^N}{N!}
\]

## 3.3 Helmholtz free energy
Using Stirling \( \ln N! \approx N\ln N - N \):
\[
F = -k_B T \ln Z_N
= -N k_B T \left[\ln\left(\frac{V}{N\lambda_T^3}\right)+1\right]
\]

## 3.4 Equation of state
\[
PV = N k_B T
\]

## 3.5 Chemical potential
\[
\mu
= \left(\frac{\partial F}{\partial N}\right)_{T,V}
= k_B T \ln\left(n\lambda_T^3\right)
\]
with \(n=N/V\).

Equivalent form:
\[
\mu = k_B T \ln\left(\frac{n}{n_Q}\right)
\]
where
\[
n_Q = \frac{1}{\lambda_T^3}
= \left(\frac{m k_B T}{2\pi \hbar^2}\right)^{3/2}
\]

## 3.6 Internal energy and heat capacity
For monoatomic ideal gas:
\[
U = \frac{3}{2} N k_B T
\]
\[
C_V = \frac{3}{2} N k_B
\]

## 3.7 Entropy (Sackur-like structure)
\[
S = -\left(\frac{\partial F}{\partial T}\right)_{V,N}
\]
giving
\[
S = N k_B
\left[
\ln\left(\frac{V}{N\lambda_T^3}\right) + \frac{5}{2}
\right]
\]

---

# 4. Classical ideal gas in 2D

## 4.1 Single-particle partition function
For area \(A\):
\[
Z_1 = \frac{A m k_B T}{2\pi \hbar^2}
\]

## 4.2 \(N\)-particle partition function
\[
Z_N = \frac{Z_1^N}{N!}
\]

## 4.3 Equation of state
\[
PA = N k_B T
\]

## 4.4 Internal energy
\[
U = N k_B T
\]

## 4.5 Heat capacity
\[
C_V = N k_B
\]

## 4.6 Chemical potential
\[
\mu = k_B T \ln\left(\frac{n}{n_Q^{(2D)}}\right)
\]
where
\[
n_Q^{(2D)} = \frac{m k_B T}{2\pi \hbar^2}
\]

## 4.7 Entropy in 2D
\[
S = N k_B \left[2 - \ln\left(\frac{n}{n_Q^{(2D)}}\right)\right]
\]

---

# 5. Quantum occupation distributions

For a single-particle state of energy \(\epsilon\):

## 5.1 Maxwell-Boltzmann
\[
\bar n(\epsilon) \approx e^{-\beta(\epsilon-\mu)}
\]

## 5.2 Fermi-Dirac
\[
f_{FD}(\epsilon)
= \frac{1}{e^{\beta(\epsilon-\mu)} + 1}
\]

## 5.3 Bose-Einstein
\[
f_{BE}(\epsilon)
= \frac{1}{e^{\beta(\epsilon-\mu)} - 1}
\]

Allowed range for bosons:
\[
\mu \le \epsilon_0
\]
where \(\epsilon_0\) is the ground-state energy.

At \(T=0\) for fermions:
\[
f_{FD}(\epsilon) =
\begin{cases}
1,& \epsilon < E_F\\
0,& \epsilon > E_F
\end{cases}
\]

---

# 6. Density of states (DOS)

## 6.1 General counting idea
If the dispersion is \(E \propto k^s\) in \(d\) dimensions, then
\[
g(E) \propto E^{d/s - 1}
\]

This one scaling rule explains many low-temperature behaviors.

---

## 6.2 Free particle in \(d\) dimensions
For quadratic dispersion:
\[
E = \frac{\hbar^2 k^2}{2m}
\]

### 1D
\[
g(E)\propto E^{-1/2}
\]

### 2D
\[
g(E)=\frac{g_s m A}{2\pi \hbar^2}
\]
constant in energy.

### 3D
\[
g(E)=\frac{g_s V}{4\pi^2}
\left(\frac{2m}{\hbar^2}\right)^{3/2}\sqrt{E}
\]

Here \(g_s\) is the spin/internal degeneracy.

---

## 6.3 Linear dispersion
For
\[
E = \hbar c k
\quad\text{or}\quad
E = \hbar v_F k
\]

### 2D
\[
g(E)\propto E
\]

### 3D
\[
g(E)\propto E^2
\]

Examples:
- Graphene near Dirac point: \(E = \hbar v_F k\)
- Photons: \(E=\hbar c k\)
- Phonons (acoustic): \(E=\hbar c_s k\)

---

# 7. Fermi gas at zero temperature

## 7.1 General idea
At \(T=0\), all states are filled up to the Fermi energy \(E_F\).

\[
N = \int_0^{E_F} g(E)\,dE
\]
\[
U = \int_0^{E_F} E\,g(E)\,dE
\]

Define the Fermi temperature:
\[
T_F = \frac{E_F}{k_B}
\]

Degenerate regime:
\[
T \ll T_F
\]

---

## 7.2 3D nonrelativistic Fermi gas
For spin-\(\tfrac12\) particles (\(g_s=2\)):
\[
k_F = (3\pi^2 n)^{1/3}
\]
\[
p_F = \hbar k_F
\]
\[
E_F = \frac{\hbar^2 k_F^2}{2m}
= \frac{\hbar^2}{2m}(3\pi^2 n)^{2/3}
\]

Energy density:
\[
\frac{U}{V} = \frac{3}{5} n E_F
\]

Average energy per particle:
\[
\frac{U}{N} = \frac{3}{5}E_F
\]

Degeneracy pressure:
\[
P = \frac{2}{3}\frac{U}{V}
= \frac{2}{5} n E_F
\]

Equivalent form:
\[
P = \frac{\hbar^2}{5m}(3\pi^2)^{2/3} n^{5/3}
\]

---

## 7.3 2D nonrelativistic Fermi gas
For spin degeneracy \(g_s\):
\[
N = \frac{g_s A}{4\pi}k_F^2
\]
so
\[
k_F = \sqrt{\frac{4\pi n}{g_s}}
\]

Fermi energy:
\[
E_F = \frac{\hbar^2 k_F^2}{2m}
= \frac{2\pi \hbar^2}{g_s m}n
\]

For spin-\(\tfrac12\), \(g_s=2\):
\[
E_F = \frac{\pi \hbar^2 n}{m}
\]

DOS is constant, so:
\[
\frac{U}{N} = \frac{E_F}{2}
\]

Pressure in 2D:
\[
P = \frac{U}{A}
\]
hence
\[
P = \frac{1}{2} n E_F
\]

---

## 7.4 2D linear dispersion (graphene-like)
For
\[
E = \hbar v_F k
\]

Since \(N \propto k_F^2\):
\[
k_F \propto \sqrt{n}
\]
and thus
\[
E_F = \hbar v_F k_F \propto \sqrt{n}
\]

More explicitly, including degeneracy \(g\):
\[
n = \frac{g}{4\pi}k_F^2
\quad\Rightarrow\quad
k_F = \sqrt{\frac{4\pi n}{g}}
\]
\[
E_F = \hbar v_F \sqrt{\frac{4\pi n}{g}}
\]

Since \(g(E)\propto E\):
\[
\frac{U}{N} = \frac{2}{3}E_F
\]

---

## 7.5 Ultra-relativistic fermions in 3D
For
\[
E = pc = \hbar c k
\]

Again:
\[
k_F = (3\pi^2 n)^{1/3}
\]
\[
E_F = \hbar c (3\pi^2 n)^{1/3}
\]

Energy density:
\[
\frac{U}{V} = \frac{3}{4} n E_F
\]

Pressure:
\[
P = \frac{1}{3}\frac{U}{V}
\]

---

# 8. Low-temperature Fermi gas corrections

For a degenerate 3D Fermi gas:
\[
\mu(T) \approx E_F
\left[
1 - \frac{\pi^2}{12}\left(\frac{k_B T}{E_F}\right)^2
\right]
\]

Internal energy:
\[
U(T) \approx U(0) + \frac{\pi^2}{4}N\frac{(k_B T)^2}{E_F}
\]

Heat capacity:
\[
C_V \propto T
\]

More precisely:
\[
C_V \approx \frac{\pi^2}{2} N k_B \frac{T}{T_F}
\]

Key idea: only particles within \(\sim k_B T\) of the Fermi surface can be thermally excited.

---

# 9. Bose gas and Bose-Einstein condensation

## 9.1 Bose-Einstein distribution
\[
f_{BE}(\epsilon) = \frac{1}{e^{\beta(\epsilon-\mu)}-1}
\]

For a free Bose gas, ground-state energy is often set to zero, so:
\[
\mu \le 0
\]

At condensation:
\[
\mu \to 0
\]

If the ground state energy is \(E_0\neq 0\), then at BEC:
\[
\mu \to E_0
\]

---

## 9.2 Number equation
\[
N = N_0 + N_{\mathrm{ex}}
\]
with
\[
N_{\mathrm{ex}} = \int_0^\infty dE\,\frac{g(E)}{e^{\beta(E-\mu)}-1}
\]

At the critical temperature:
\[
N_0 \to 0,\qquad N = N_{\mathrm{ex}}^{\max}(T_c)
\]

---

## 9.3 3D free Bose gas critical temperature
For nonrelativistic bosons in 3D:
\[
n = \frac{1}{\lambda_T^3}\,\zeta\left(\frac32\right)
\]
at \(T=T_c\), so
\[
T_c =
\frac{2\pi \hbar^2}{m k_B}
\left(
\frac{n}{\zeta(3/2)}
\right)^{2/3}
\]

where
\[
\zeta(3/2)\approx 2.612
\]

Below \(T_c\):
\[
\frac{N_0}{N} = 1 - \left(\frac{T}{T_c}\right)^{3/2}
\]

---

## 9.4 BEC and dimensionality
For free nonrelativistic bosons:
- 3D: BEC possible
- 2D: no BEC in thermodynamic limit
- 1D: no BEC in thermodynamic limit

Reason: the excited-state integral diverges too strongly at low energy in low dimensions.

---

## 9.5 BEC in a 2D harmonic trap
For isotropic 2D trap:
\[
H = \frac{p^2}{2m} + \frac12 m\omega_0^2(x^2+y^2)
\]

Single-particle energies:
\[
E_{n_x,n_y} = \hbar\omega_0(n_x+n_y+1)
\]

If
\[
m = n_x+n_y
\]
then
\[
E_m = \hbar\omega_0(m+1)
\]
with degeneracy
\[
g_m = m+1
\]

At BEC:
\[
\mu \to E_0 = \hbar\omega_0
\]

In the limit \(k_B T \gg \hbar\omega_0\), the maximum number of atoms in excited states scales as
\[
N_{\mathrm{ex}}^{\max}\propto \left(\frac{k_B T}{\hbar\omega_0}\right)^2
\]
so condensation becomes possible in the trap.

---

# 10. Bosons or particles on a single site with interaction

For occupation number \(n=0,1,2,\dots\), with energy
\[
E_n = n\epsilon + U n(n-1)
\]

In the grand canonical ensemble:
\[
\Xi = \sum_{n=0}^{\infty}
e^{-\beta(E_n-\mu n)}
=
\sum_{n=0}^{\infty}
e^{-\beta[n\epsilon + U n(n-1)-\mu n]}
\]

Mean number:
\[
\langle n\rangle
=
\frac{\sum_{n=0}^{\infty}
n\,e^{-\beta(E_n-\mu n)}}
{\sum_{n=0}^{\infty}
e^{-\beta(E_n-\mu n)}}
\]

## 10.1 Noninteracting case \(U=0\)
Then
\[
E_n = n\epsilon
\]
and
\[
\Xi = \sum_{n=0}^{\infty} e^{-\beta n(\epsilon-\mu)}
= \frac{1}{1-e^{-\beta(\epsilon-\mu)}}
\]
provided \(\mu<\epsilon\).

Hence
\[
\langle n\rangle
= \frac{1}{e^{\beta(\epsilon-\mu)}-1}
\]

## 10.2 Hard-core limit \(U\to\infty\)
Only \(n=0,1\) are allowed:
\[
\Xi = 1 + e^{-\beta(\epsilon-\mu)}
\]
\[
\langle n\rangle = \frac{1}{e^{\beta(\epsilon-\mu)}+1}
\]

So hard-core bosons on one site behave like fermions in occupancy.

---

# 11. Hubbard model in the atomic limit

For one site:
\[
H_i = U n_{i\uparrow}n_{i\downarrow}
\]

Possible states at each site:
- empty: \(E=0,\ N=0\)
- spin up only: \(E=0,\ N=1\)
- spin down only: \(E=0,\ N=1\)
- double occupancy: \(E=U,\ N=2\)

Single-site grand partition function:
\[
\Xi_1 = 1 + 2 e^{\beta\mu} + e^{\beta(2\mu-U)}
\]

For \(N_L\) independent sites:
\[
\Xi = \Xi_1^{N_L}
\]

Grand potential:
\[
\Omega_G = -N_L k_B T \ln \Xi_1
\]

Average particle number:
\[
\langle N\rangle
=
\frac{1}{\beta}\frac{\partial \ln \Xi}{\partial \mu}
=
N_L\frac{2e^{\beta\mu}+2e^{\beta(2\mu-U)}}{1+2e^{\beta\mu}+e^{\beta(2\mu-U)}}
\]

Average energy:
\[
U_{\text{avg}}
=
N_L
\frac{U e^{\beta(2\mu-U)}}
{1+2e^{\beta\mu}+e^{\beta(2\mu-U)}}
\]

Heat capacity:
\[
C = \left(\frac{\partial U_{\text{avg}}}{\partial T}\right)_{\mu}
\]

---

# 12. Few-level systems

## 12.1 Single particle / atom with levels \(\epsilon_i\)
\[
Z_1 = \sum_i e^{-\beta \epsilon_i}
\]

Probability of level \(i\):
\[
p_i = \frac{e^{-\beta\epsilon_i}}{Z_1}
\]

Average energy:
\[
U_1 = \sum_i p_i \epsilon_i
\]

Entropy:
\[
S_1 = -k_B \sum_i p_i \ln p_i
\]

For \(N\) distinguishable frozen atoms:
\[
Z_N = Z_1^N
\]
\[
F = -N k_B T \ln Z_1
\]

At very high temperature with \(k\) levels:
\[
p_i \to \frac{1}{k}
\]
\[
S \to N k_B \ln k
\]

At \(T\to 0\):
- unique ground state:
  \[
  S\to 0
  \]
- \(g_0\)-fold degenerate ground state:
  \[
  S\to N k_B \ln g_0
  \]

---

# 13. Multiplicity and combinatorics

## 13.1 Distinguishable particles in boxes/levels
If \(N_i\) particles occupy level \(i\), with \(\sum_i N_i=N\), multiplicity is
\[
g = \frac{N!}{\prod_i N_i!}
\]

## 13.2 Bosons in \(k\) levels
Number of ways to place \(N\) identical bosons into \(k\) levels:
\[
\Omega_{\text{boson}} = \binom{N+k-1}{k-1}
\]

## 13.3 Fermions in \(k\) levels
If each level can hold at most one fermion:
\[
\Omega_{\text{fermion}} = \binom{k}{N}
\]

Entropy from multiplicity:
\[
S = k_B \ln \Omega
\]

---

# 14. Maximum entropy principle

To maximize entropy
\[
S = -k_B \sum_\alpha p_\alpha \ln p_\alpha
\]
subject to constraints:

Normalization:
\[
\sum_\alpha p_\alpha = 1
\]

Average value constraint:
\[
\sum_\alpha p_\alpha A_\alpha = \langle A\rangle
\]

Use Lagrange multipliers:
\[
\delta\left[
-k_B\sum_\alpha p_\alpha \ln p_\alpha
-\lambda\left(\sum_\alpha p_\alpha-1\right)
-\gamma\left(\sum_\alpha p_\alpha A_\alpha-\langle A\rangle\right)
\right]=0
\]

Solution:
\[
p_\alpha \propto e^{-\gamma A_\alpha}
\]

This is the origin of exponential / Boltzmann-type distributions.

---

# 15. Harmonic oscillator

## 15.1 1D quantum harmonic oscillator
Energy levels:
\[
E_n = \hbar\omega\left(n+\frac12\right)
\]

Partition function:
\[
Z = \sum_{n=0}^{\infty} e^{-\beta\hbar\omega(n+1/2)}
= \frac{e^{-\beta\hbar\omega/2}}{1-e^{-\beta\hbar\omega}}
\]

If zero-point energy is ignored:
\[
Z = \frac{1}{1-e^{-\beta\hbar\omega}}
\]

Average energy including zero-point:
\[
U = \hbar\omega\left(\frac12 + \frac{1}{e^{\beta\hbar\omega}-1}\right)
\]

Heat capacity:
\[
C_V
= k_B
\left(\frac{\beta\hbar\omega}{1}\right)^2
\frac{e^{\beta\hbar\omega}}{(e^{\beta\hbar\omega}-1)^2}
\]

High-temperature limit:
\[
k_B T \gg \hbar\omega
\quad\Rightarrow\quad
U \approx k_B T
\]
per 1D oscillator mode, excluding zero-point contribution to heat capacity.

---

## 15.2 3D anisotropic oscillator
\[
E = \sum_{i=x,y,z}\hbar\omega_i\left(n_i+\frac12\right)
\]

Partition function:
\[
Z
=
\prod_{i=x,y,z}
\frac{e^{-\beta\hbar\omega_i/2}}{1-e^{-\beta\hbar\omega_i}}
\]

At high \(T\):
\[
U \approx 3 k_B T
\]
per particle oscillator.

For \(N\) independent 3D oscillators:
\[
U \approx 3N k_B T,\qquad
C_V \approx 3N k_B
\]

---

# 16. Phonons and Debye model

## 16.1 Debye idea
Replace discrete phonon modes by continuum up to Debye cutoff \(\omega_D\), chosen so total number of modes is correct.

For linear dispersion:
\[
\omega = c_s k
\]

In \(d\) dimensions:
\[
g(\omega)\propto \omega^{d-1}
\]

Average energy:
\[
U = \int_0^{\omega_D} d\omega\,
g(\omega)\,
\frac{\hbar\omega}{e^{\beta\hbar\omega}-1}
\]

Low-temperature scaling:
\[
C_V \propto T^d
\]

Hence:
- 1D Debye: \(C_V\propto T\)
- 2D Debye: \(C_V\propto T^2\)
- 3D Debye: \(C_V\propto T^3\)

High-temperature limit:
\[
C_V \to d N k_B
\]
for \(d\)-dimensional solid with appropriate number of modes.

---

# 17. Spin waves (magnons)

For 3D ferromagnet at low temperature:
\[
\hbar\omega \propto k^2
\]

Because dispersion is quadratic in 3D:
\[
g(\omega)\propto \sqrt{\omega}
\]

Average energy:
\[
U \sim \int_0^\infty d\omega\,
\frac{\omega^{3/2}}{e^{\beta\hbar\omega}-1}
\]

So heat capacity scales as:
\[
C_V \propto T^{3/2}
\]

Comparison:
- phonons in 3D: \(T^3\)
- spin waves in 3D ferromagnet: \(T^{3/2}\)

Thus at sufficiently low \(T\), spin-wave contribution dominates over phonons.

---

# 18. Photon gas / blackbody radiation

Photons are bosons with
\[
E = \hbar\omega = pc
\]
and chemical potential
\[
\mu_\gamma = 0
\]

This is crucial in equilibrium radiation problems.

## 18.1 Density of states
In 3D:
\[
g(\omega)\propto \omega^2
\]

## 18.2 Energy density
\[
u = \frac{U}{V} = a T^4
\]
where \(a\) is the radiation constant.

## 18.3 Pressure
\[
P = \frac{1}{3}\frac{U}{V}
\]

## 18.4 Number density
\[
n_\gamma \propto T^3
\]

Planck occupation number:
\[
\bar n(\omega)=\frac{1}{e^{\beta\hbar\omega}-1}
\]

---

# 19. Chemical reactions and equilibrium

For a reaction
\[
\sum_i \nu_i A_i = 0
\]
the equilibrium condition is
\[
\sum_i \nu_i \mu_i = 0
\]
with reactants/products assigned appropriate signs.

Examples:

## 19.1 \(2CO + O_2 \rightleftharpoons 2CO_2\)
\[
2\mu_{CO} + \mu_{O_2} = 2\mu_{CO_2}
\]

## 19.2 \(2C_2H_6 + 7O_2 \rightleftharpoons 6H_2O + 4CO_2\)
\[
2\mu_{C_2H_6} + 7\mu_{O_2}
=
6\mu_{H_2O} + 4\mu_{CO_2}
\]

## 19.3 \(e^+ + e^- \rightleftharpoons \gamma\)
Since
\[
\mu_\gamma = 0
\]
equilibrium requires
\[
\mu_+ + \mu_- = 0
\]

If the gas is charge neutral and \(\mu_+=\mu_-\), then
\[
\mu_+ = \mu_- = 0
\]

---

# 20. Real gases and equations of state

## 20.1 Ideal gas
\[
P(V,N,T) = \frac{N k_B T}{V}
\]

## 20.2 Van der Waals gas
\[
\left(P + a\frac{N^2}{V^2}\right)(V-Nb)=N k_B T
\]

Main feature captured beyond ideal gas:
- finite molecular size
- attractive interactions
- liquid-gas phase transition behavior

## 20.3 Modified ideal form \(P(V-Nb)=Nk_B T\)
\[
P = \frac{N k_B T}{V-Nb}
\]

Useful thermodynamic identity:
\[
\left(\frac{\partial U}{\partial V}\right)_T
=
T\left(\frac{\partial P}{\partial T}\right)_V - P
\]

For
\[
P(V-Nb)=Nk_B T
\]
we have
\[
\left(\frac{\partial P}{\partial T}\right)_V = \frac{Nk_B}{V-Nb}
\]
so
\[
T\left(\frac{\partial P}{\partial T}\right)_V - P = 0
\]
which implies
\[
\left(\frac{\partial U}{\partial V}\right)_T = 0
\]
therefore
\[
U = U(T)
\]
only.

## 20.4 Dieterici equation
Usually written in a form like
\[
P(V-b)\exp\!\left(\frac{a}{k_B T V}\right)=N k_B T
\]
or equivalent rescaled form depending on notation.

Typical critical-point method:
\[
\left(\frac{\partial P}{\partial V}\right)_T = 0,
\qquad
\left(\frac{\partial^2 P}{\partial V^2}\right)_T = 0
\]

Reduced variables:
\[
\bar P = \frac{P}{P_c},
\qquad
\bar V = \frac{V}{V_c},
\qquad
\bar T = \frac{T}{T_c}
\]

---

# 21. Useful derivative identities

## 21.1 From Helmholtz free energy
\[
F = U-TS
\]
\[
dF=-S\,dT - P\,dV + \mu\,dN
\]

## 21.2 Maxwell relation
\[
\left(\frac{\partial S}{\partial V}\right)_{T,N}
=
\left(\frac{\partial P}{\partial T}\right)_{V,N}
\]

## 21.3 Useful formula for internal energy from equation of state
\[
\left(\frac{\partial U}{\partial V}\right)_T
=
T\left(\frac{\partial P}{\partial T}\right)_V - P
\]

## 21.4 Pressure from free energy
\[
P = -\left(\frac{\partial F}{\partial V}\right)_{T,N}
\]

## 21.5 Chemical potential from free energy
\[
\mu = \left(\frac{\partial F}{\partial N}\right)_{T,V}
\]

---

# 22. Rubber band thermodynamics

If
\[
dE = T\,dS + f\,dL + \mu\,dM
\]
where \(f\) is tension, \(L\) is length, \(M\) is mass,

then with
\[
F = E - TS
\]
we get
\[
dF = -S\,dT + f\,dL + \mu\,dM
\]

Hence:
\[
f = \left(\frac{\partial F}{\partial L}\right)_{T,M}
\]
\[
\mu = \left(\frac{\partial F}{\partial M}\right)_{T,L}
\]

If \(x = L/M\) and \(F = M\phi(x,T)\), be careful with chain rule when differentiating.

A useful relation in those problems is often:
\[
\mu = \frac{F}{M} - f x
\]
when \(x=L/M\) and the functional form allows it.

---

# 23. Trap potentials and partition functions

For a classical gas in external potential \(V(\mathbf r)\):
\[
Z_1 = \frac{1}{h^3}\int d^3p\,d^3r\,
e^{-\beta\left(\frac{p^2}{2m}+V(\mathbf r)\right)}
\]

Momentum and position factorize:
\[
Z_1
=
\left[
\frac{1}{h^3}\int d^3p\, e^{-\beta p^2/2m}
\right]
\left[
\int d^3r\, e^{-\beta V(\mathbf r)}
\right]
\]

For harmonic trap:
\[
V(\mathbf r)=a r^2
\]
or
\[
V(\mathbf r)=\frac12m\omega^2r^2
\]
Gaussian integrals are the main tool.

---

# 24. Equipartition theorem

Each quadratic term in the Hamiltonian contributes
\[
\frac12 k_B T
\]
to the average energy in the classical regime.

Examples:
- free particle in 3D:
  \[
  U = \frac32 k_B T
  \]
  per particle.
- 1D harmonic oscillator:
  kinetic + potential = \(k_B T\)
- 3D harmonic oscillator:
  six quadratic terms total:
  \[
  U = 3k_B T
  \]
  per particle.

Condition for classical limit:
\[
k_B T \gg \text{level spacing}
\]
for example \(k_B T \gg \hbar\omega\) in oscillator problems.

---

# 25. Quick asymptotic checklist

## Fermions
- \(T=0\): fill states up to \(E_F\)
- low \(T\): \(\mu(T)\) decreases slightly
- low \(T\): \(C_V \propto T\)

## Bosons
- \(\mu\) increases toward ground-state energy from below as \(T\) decreases
- at BEC: \(\mu \to E_0\)
- free-space BEC depends strongly on dimension

## Phonons
- linear dispersion
- in \(d\) dimensions:
  \[
  C_V \propto T^d
  \]

## Spin waves in 3D ferromagnet
- quadratic dispersion
- low \(T\):
  \[
  C_V \propto T^{3/2}
  \]

## Classical gas
- \(\mu\) becomes more negative as \(T\) rises at fixed density
- quantum effects important when
  \[
  n\lambda_T^d \gtrsim 1
  \]

---

# 26. Common exam shortcuts

## 26.1 To find \(E_F\)
1. Count states in \(k\)-space up to \(k_F\)
2. Relate \(N\) to \(k_F\)
3. Convert \(k_F \to E_F\) using dispersion

## 26.2 To find average energy at \(T=0\)
Use
\[
U = \int_0^{E_F} E\,g(E)\,dE
\]
and divide by \(N\).

## 26.3 To find pressure of degenerate gas
Either:
\[
P = -\left(\frac{\partial U}{\partial V}\right)_{S,N}
\]
or use known relations:
- nonrelativistic 3D:
  \[
  P = \frac{2}{3}\frac{U}{V}
  \]
- ultra-relativistic:
  \[
  P = \frac{1}{3}\frac{U}{V}
  \]
- 2D nonrelativistic:
  \[
  P = \frac{U}{A}
  \]

## 26.4 To check BEC possibility
Look at low-energy behavior of
\[
N_{\mathrm{ex}} \sim \int dE\,\frac{g(E)}{e^{\beta E}-1}
\]
If the integral diverges too strongly at low \(E\), free-space BEC fails.

## 26.5 To get entropy at \(T\to\infty\)
If all \(k\) levels equally likely:
\[
S = N k_B \ln k
\]
for \(N\) distinguishable independent particles.

## 26.6 To get entropy at \(T\to 0\)
- unique ground state:
  \[
  S=0
  \]
- residual degeneracy \(g_0\):
  \[
  S = k_B\ln g_0
  \]
or \(N k_B \ln g_0\) if each site/particle independently has that degeneracy.

---

# 27. Frequently used integrals and sums

Geometric series:
\[
\sum_{n=0}^\infty x^n = \frac{1}{1-x}
\qquad (|x|<1)
\]

Weighted geometric series:
\[
\sum_{n=0}^\infty n x^n = \frac{x}{(1-x)^2}
\]

Gaussian integral:
\[
\int_{-\infty}^{\infty} e^{-a x^2}\,dx = \sqrt{\frac{\pi}{a}}
\]

Gamma-function-type integral:
\[
\int_0^\infty x^m e^{-a x}\,dx = \frac{\Gamma(m+1)}{a^{m+1}}
\]

Bose integral:
\[
\int_0^\infty \frac{x^{s-1}}{e^x-1}\,dx
=
\Gamma(s)\zeta(s)
\]

Fermi integral:
\[
\int_0^\infty \frac{x^{s-1}}{e^x+1}\,dx
=
\left(1-2^{1-s}\right)\Gamma(s)\zeta(s)
\]

Gaussian moments:
For normalized standard Gaussian,
\[
\langle x^2\rangle = 1,\qquad
\langle x^4\rangle = 3
\]

---

# 28. Final one-page memory list

If you only remember a few things, remember these:

\[
F = -k_B T \ln Z
\]
\[
\Omega_G = -k_B T \ln \Xi
\]
\[
U = -\frac{\partial}{\partial \beta}\ln Z
\]
\[
S = -\left(\frac{\partial F}{\partial T}\right)_{V,N}
\]
\[
P = -\left(\frac{\partial F}{\partial V}\right)_{T,N}
\]
\[
\mu = \left(\frac{\partial F}{\partial N}\right)_{T,V}
\]

\[
f_{FD} = \frac{1}{e^{\beta(\epsilon-\mu)}+1},
\qquad
f_{BE} = \frac{1}{e^{\beta(\epsilon-\mu)}-1}
\]

\[
g(E)\propto E^{d/s-1}
\quad\text{if}\quad E\propto k^s
\]

\[
E_F^{3D} = \frac{\hbar^2}{2m}(3\pi^2 n)^{2/3}
\]
\[
E_F^{2D} = \frac{2\pi\hbar^2}{g_s m}n
\]

\[
P_{\text{NR,3D}} = \frac{2}{5}nE_F
\]
\[
P_{\text{UR,3D}} = \frac{1}{3}\frac{U}{V}
\]

\[
T_c^{\text{BEC,3D}}
=
\frac{2\pi \hbar^2}{m k_B}
\left(\frac{n}{\zeta(3/2)}\right)^{2/3}
\]

\[
C_V^{\text{phonon}} \propto T^d
\]
\[
C_V^{\text{spin wave in 3D}} \propto T^{3/2}
\]

\[
\mu_\gamma = 0
\]
\[
P_{\text{photon}} = \frac13 \frac{U}{V}
\]

\[
\left(\frac{\partial U}{\partial V}\right)_T
=
T\left(\frac{\partial P}{\partial T}\right)_V - P
\]

That is most of the course in compressed form.