# EE2103 Semiconductor Fundamentals — Master Formula Sheet

Course: **EE2103 Semiconductor Fundamentals**  
Purpose: One-page-to-many-page master reference for the semiconductor notebook sequence.

This formula sheet is organized by concept rather than lecture number.  
Use the exact constants given in each tutorial/exam problem when they differ from the standard values below.

---

# 0. Constants, Units, and Conventions

## Fundamental constants

| Quantity | Symbol | Typical value |
|---|---:|---:|
| Electron charge magnitude | \(q\) | \(1.6\times 10^{-19}\,\text{C}\) |
| Boltzmann constant | \(k_B\) | \(1.38\times 10^{-23}\,\text{J/K}\) |
| Planck constant | \(h\) | \(6.626\times 10^{-34}\,\text{J s}\) |
| Reduced Planck constant | \(\hbar\) | \(1.055\times 10^{-34}\,\text{J s}\) |
| Speed of light | \(c\) | \(3.0\times 10^{8}\,\text{m/s}\) |
| Free electron mass | \(m_0\) | \(9.11\times 10^{-31}\,\text{kg}\) |
| Vacuum permittivity | \(\epsilon_0\) | \(8.85\times 10^{-14}\,\text{F/cm}\) |

At \(T=300\,\text{K}\):

\[
\frac{kT}{q} \approx 0.0259\,\text{V}
\]

When using energy in eV, we often write:

\[
kT \approx 0.0259\,\text{eV}
\]

because \(1\,\text{eV}\) corresponds to \(q\) joules.

---

## Silicon values commonly used in EE2103

Use the problem statement if different.

| Quantity | Symbol | Typical value |
|---|---:|---:|
| Silicon bandgap at 300 K | \(E_g\) | \(1.12\,\text{eV}\) |
| Silicon intrinsic carrier concentration | \(n_i\) | \(10^{10}\) to \(1.5\times10^{10}\,\text{cm}^{-3}\) |
| Silicon relative permittivity | \(\epsilon_r\) | \(11.7\) or \(11.8\) |
| Silicon permittivity | \(\epsilon_s\) | \(\epsilon_r\epsilon_0\) |
| Conduction-band effective DOS | \(N_C\) | \(2.8\times10^{19}\,\text{cm}^{-3}\) |
| Valence-band effective DOS | \(N_V\) | \(1.04\times10^{19}\,\text{cm}^{-3}\) |

---

## Unit conversions

\[
1\,\text{cm} = 10^4\,\mu\text{m}
\]

\[
1\,\mu\text{m} = 10^{-4}\,\text{cm}
\]

\[
1\,\text{nm} = 10^{-7}\,\text{cm}
\]

\[
1\,\text{\AA} = 10^{-8}\,\text{cm}
\]

\[
1\,\text{eV} = 1.6\times10^{-19}\,\text{J}
\]

For photon energy:

\[
E(\text{eV}) \approx \frac{1.24}{\lambda(\mu\text{m})}
\]

or

\[
E(\text{eV}) \approx \frac{1240}{\lambda(\text{nm})}
\]

---

# 1. Band Structure, Effective Mass, and Photons

## Free-electron-like parabolic band

For a parabolic conduction band:

\[
E - E_C =
\frac{\hbar^2 k^2}{2m_n^*}
\]

For a parabolic valence band near the top:

\[
E_V - E =
\frac{\hbar^2 k^2}{2m_p^*}
\]

---

## Effective mass from band curvature

\[
\frac{1}{m^*}
=
\frac{1}{\hbar^2}
\frac{d^2E}{dk^2}
\]

Equivalently:

\[
m^* =
\frac{\hbar^2}{d^2E/dk^2}
\]

Physical meaning:

- large curvature \(\Rightarrow\) small effective mass
- small curvature \(\Rightarrow\) large effective mass
- negative curvature \(\Rightarrow\) negative electron effective mass, usually treated as positive hole effective mass

---

## Group velocity

\[
v_g =
\frac{1}{\hbar}
\frac{dE}{dk}
\]

The slope of the \(E-k\) curve determines carrier velocity.

---

## Photon energy

\[
E = hf = \frac{hc}{\lambda}
\]

Maximum wavelength for excitation/emission/photoemission:

\[
\lambda_{\max} =
\frac{hc}{E}
\]

In convenient units:

\[
\lambda_{\max}(\text{nm})
=
\frac{1240}{E(\text{eV})}
\]

\[
\lambda_{\max}(\mu\text{m})
=
\frac{1.24}{E(\text{eV})}
\]

---

## Direct vs indirect bandgap

Direct bandgap:

\[
k_{\text{CB min}} = k_{\text{VB max}}
\]

Indirect bandgap:

\[
k_{\text{CB min}} \neq k_{\text{VB max}}
\]

Physical meaning:

- direct bandgap materials emit light efficiently
- indirect bandgap materials require phonon assistance and emit light less efficiently

---

# 2. Intrinsic and Extrinsic Semiconductors

## Intrinsic semiconductor

For intrinsic material:

\[
n_0=p_0=n_i
\]

where:

- \(n_0\): equilibrium electron concentration
- \(p_0\): equilibrium hole concentration
- \(n_i\): intrinsic carrier concentration

---

## n-type semiconductor

For donor doping with complete ionization and \(N_D \gg n_i\):

\[
n_0 \approx N_D
\]

\[
p_0 =
\frac{n_i^2}{n_0}
\approx
\frac{n_i^2}{N_D}
\]

Electrons are majority carriers.  
Holes are minority carriers.

---

## p-type semiconductor

For acceptor doping with complete ionization and \(N_A \gg n_i\):

\[
p_0 \approx N_A
\]

\[
n_0 =
\frac{n_i^2}{p_0}
\approx
\frac{n_i^2}{N_A}
\]

Holes are majority carriers.  
Electrons are minority carriers.

---

## Mass action law

At thermal equilibrium:

\[
n_0p_0=n_i^2
\]

This is one of the most important formulas in the course.

---

## Charge neutrality

General charge neutrality:

\[
p_0 + N_D^+ = n_0 + N_A^-
\]

With complete ionization:

\[
p_0 + N_D = n_0 + N_A
\]

Equivalent form:

\[
n_0-p_0=N_D-N_A
\]

---

## Compensated semiconductor

If both donors and acceptors exist, use:

\[
n_0p_0=n_i^2
\]

\[
n_0-p_0=N_D-N_A
\]

Solving for \(n_0\):

\[
n_0 =
\frac{
(N_D-N_A)
+
\sqrt{(N_D-N_A)^2+4n_i^2}
}{2}
\]

Then:

\[
p_0 =
\frac{n_i^2}{n_0}
\]

Alternative solving for \(p_0\):

\[
p_0 =
\frac{
(N_A-N_D)
+
\sqrt{(N_A-N_D)^2+4n_i^2}
}{2}
\]

Then:

\[
n_0 =
\frac{n_i^2}{p_0}
\]

---

## Hydrogenic dopant binding energy

For a shallow donor modeled like hydrogen:

\[
E_D \approx 13.6\,\text{eV}
\frac{m_r^*}{\epsilon_r^2}
\]

where:

\[
m_r^* = \frac{m_n^*}{m_0}
\]

For acceptors, use hole effective mass approximately:

\[
E_A \approx 13.6\,\text{eV}
\frac{m_{p,r}^*}{\epsilon_r^2}
\]

Physical meaning:

- larger effective mass \(\Rightarrow\) stronger binding
- larger dielectric constant \(\Rightarrow\) weaker binding

---

# 3. Fermi-Dirac Statistics, DOS, and Carrier Concentration

## Fermi-Dirac distribution

Probability that an energy state \(E\) is occupied by an electron:

\[
f(E)=
\frac{1}
{1+\exp\left(\frac{E-E_F}{kT}\right)}
\]

At \(E=E_F\):

\[
f(E_F)=\frac{1}{2}
\]

If \(E \gg E_F\):

\[
f(E)\approx 0
\]

If \(E \ll E_F\):

\[
f(E)\approx 1
\]

---

## Probability that a state is empty

\[
1-f(E)
\]

For a state deep below \(E_F\), empty probability is very small.

---

## Maxwell-Boltzmann approximation

If:

\[
E-E_F \gg kT
\]

then:

\[
f(E)
\approx
\exp\left(-\frac{E-E_F}{kT}\right)
\]

Common semiconductor condition:

\[
E_C-E_F > 3kT
\]

for nondegenerate n-type material.

---

## Effective density of states

Conduction band effective DOS:

\[
N_C =
2
\left(
\frac{2\pi m_n^*kT}{h^2}
\right)^{3/2}
\]

Valence band effective DOS:

\[
N_V =
2
\left(
\frac{2\pi m_p^*kT}{h^2}
\right)^{3/2}
\]

Temperature dependence:

\[
N_C(T)=N_{C0}
\left(\frac{T}{300}\right)^{3/2}
\]

\[
N_V(T)=N_{V0}
\left(\frac{T}{300}\right)^{3/2}
\]

---

## Electron concentration

\[
n_0 =
N_C
\exp\left(
-\frac{E_C-E_F}{kT}
\right)
\]

Equivalent form:

\[
n_0 =
n_i
\exp\left(
\frac{E_F-E_i}{kT}
\right)
\]

---

## Hole concentration

\[
p_0 =
N_V
\exp\left(
-\frac{E_F-E_V}{kT}
\right)
\]

Equivalent form:

\[
p_0 =
n_i
\exp\left(
\frac{E_i-E_F}{kT}
\right)
\]

---

## Fermi level relative to conduction band

From electron concentration:

\[
E_C-E_F =
kT\ln\left(
\frac{N_C}{n_0}
\right)
\]

For n-type with \(n_0\approx N_D\):

\[
E_C-E_F =
kT\ln\left(
\frac{N_C}{N_D}
\right)
\]

---

## Fermi level relative to valence band

From hole concentration:

\[
E_F-E_V =
kT\ln\left(
\frac{N_V}{p_0}
\right)
\]

For p-type with \(p_0\approx N_A\):

\[
E_F-E_V =
kT\ln\left(
\frac{N_V}{N_A}
\right)
\]

---

## Fermi level relative to intrinsic level

For electrons:

\[
E_F-E_i =
kT\ln\left(
\frac{n_0}{n_i}
\right)
\]

For holes:

\[
E_i-E_F =
kT\ln\left(
\frac{p_0}{n_i}
\right)
\]

---

## Intrinsic carrier concentration

\[
n_i =
\sqrt{N_CN_V}
\exp\left(
-\frac{E_g}{2kT}
\right)
\]

Squaring:

\[
n_i^2 =
N_CN_V
\exp\left(
-\frac{E_g}{kT}
\right)
\]

Solving for bandgap:

\[
E_g =
kT
\ln\left(
\frac{N_CN_V}{n_i^2}
\right)
\]

---

# 4. Carrier Transport: Drift, Diffusion, Mobility, Resistivity

## Electric field from potential

\[
\xi =
-\frac{dV}{dx}
\]

---

## Electric field from conduction band bending

In the convention used in EE2103:

\[
\xi =
\frac{1}{q}
\frac{dE_C}{dx}
\]

Useful intuition:

- slope of \(E_C(x)\) tells the effective electric field
- if \(E_C\) increases with \(x\), field points in \(+x\) direction

---

## Drift velocity

For electrons:

\[
v_{dn}=-\mu_n\xi
\]

For holes:

\[
v_{dp}=\mu_p\xi
\]

Mobility:

\[
\mu_n=
\frac{q\tau_{cn}}{m_n^*}
\]

\[
\mu_p=
\frac{q\tau_{cp}}{m_p^*}
\]

---

## Drift current density

Electron drift current:

\[
J_{n,\text{drift}}=
qn\mu_n\xi
\]

Hole drift current:

\[
J_{p,\text{drift}}=
qp\mu_p\xi
\]

Total drift current:

\[
J_{\text{drift}}=
q(n\mu_n+p\mu_p)\xi
\]

---

## Conductivity and resistivity

Conductivity:

\[
\sigma=
q(n\mu_n+p\mu_p)
\]

Resistivity:

\[
\rho=
\frac{1}{\sigma}
=
\frac{1}{q(n\mu_n+p\mu_p)}
\]

For strongly n-type:

\[
\sigma\approx qN_D\mu_n
\]

\[
\rho\approx
\frac{1}{qN_D\mu_n}
\]

For strongly p-type:

\[
\sigma\approx qN_A\mu_p
\]

\[
\rho\approx
\frac{1}{qN_A\mu_p}
\]

---

## Resistance of a semiconductor bar

\[
R=
\rho\frac{L}{A}
\]

or:

\[
R=
\frac{L}{\sigma A}
\]

Electric field across a bar:

\[
\xi =
\frac{V}{L}
\]

Current:

\[
I=JA
\]

---

## Diffusion current density

Electron diffusion current:

\[
J_{n,\text{diff}}=
qD_n\frac{dn}{dx}
\]

Hole diffusion current:

\[
J_{p,\text{diff}}=
-qD_p\frac{dp}{dx}
\]

Important sign intuition:

- electrons diffuse from high \(n\) to low \(n\), but electron current is opposite electron motion
- holes diffuse from high \(p\) to low \(p\), and hole current follows hole motion

---

## Total electron and hole currents

Electron current:

\[
J_n =
qn\mu_n\xi
+
qD_n\frac{dn}{dx}
\]

Hole current:

\[
J_p =
qp\mu_p\xi
-
qD_p\frac{dp}{dx}
\]

Total current:

\[
J =
J_n+J_p
\]

---

## Einstein relation

\[
D_n =
\frac{kT}{q}\mu_n
\]

\[
D_p =
\frac{kT}{q}\mu_p
\]

At 300 K:

\[
D_n \approx 0.0259\mu_n
\]

\[
D_p \approx 0.0259\mu_p
\]

when \(D\) is in \(\text{cm}^2/\text{s}\) and \(\mu\) is in \(\text{cm}^2/\text{V s}\).

---

## Electric field required to cancel diffusion current

For electrons, if \(J_n=0\):

\[
qn\mu_n\xi
+
qD_n\frac{dn}{dx}=0
\]

\[
\xi =
-\frac{D_n}{\mu_n}
\frac{1}{n}
\frac{dn}{dx}
\]

Using Einstein relation:

\[
\xi =
-\frac{kT}{q}
\frac{1}{n}
\frac{dn}{dx}
\]

Equivalently:

\[
\xi =
-\frac{kT}{q}
\frac{d}{dx}
\ln n
\]

For \(n(x)=n_0e^{-x/L}\):

\[
\frac{1}{n}\frac{dn}{dx}
=
-\frac{1}{L}
\]

so:

\[
\xi =
\frac{kT}{qL}
\]

---

# 5. Non-Equilibrium Carriers

## Excess carriers

Under illumination or injection:

\[
n=n_0+\Delta n
\]

\[
p=p_0+\Delta p
\]

For electron-hole pair generation:

\[
\Delta n = \Delta p
\]

---

## Low-level injection

For p-type material:

\[
\Delta n \ll p_0
\]

A practical EE2103-style condition:

\[
\Delta n < 0.1p_0
\]

For n-type material:

\[
\Delta p \ll n_0
\]

Practical condition:

\[
\Delta p < 0.1n_0
\]

---

## Steady-state excess carrier concentration

If uniform generation \(G_L\) is balanced by recombination:

For minority electrons in p-type:

\[
\Delta n_{\text{ss}} =
G_L\tau_n
\]

For minority holes in n-type:

\[
\Delta p_{\text{ss}} =
G_L\tau_p
\]

---

## Maximum generation rate for low-level injection

For p-type:

\[
G_{L,\max}
=
\frac{0.1p_0}{\tau_n}
\]

For n-type:

\[
G_{L,\max}
=
\frac{0.1n_0}{\tau_p}
\]

---

## Time decay after light is turned off

For excess electrons:

\[
\Delta n(t)
=
\Delta n(0)e^{-t/\tau_n}
\]

For excess holes:

\[
\Delta p(t)
=
\Delta p(0)e^{-t/\tau_p}
\]

If the light was on long enough to reach steady state:

\[
\Delta n(0)=G_L\tau_n
\]

\[
\Delta p(0)=G_L\tau_p
\]

---

## Conductivity under excess carriers

\[
\sigma(t)
=
q\mu_n[n_0+\Delta n(t)]
+
q\mu_p[p_0+\Delta p(t)]
\]

Since \(\Delta n=\Delta p\):

\[
\sigma(t)
=
q(n_0\mu_n+p_0\mu_p)
+
q(\mu_n+\mu_p)\Delta n(t)
\]

For strongly n-type with \(n_0\gg p_0\):

\[
\sigma(t)
\approx
qn_0\mu_n
+
q(\mu_n+\mu_p)\Delta p(t)
\]

Current through a bar:

\[
I(t)=\sigma(t)\xi A
\]

with:

\[
\xi=\frac{V}{L}
\]

---

# 6. Minority Carrier Diffusion and Diffusion Length

## Diffusion length

Electron diffusion length:

\[
L_n =
\sqrt{D_n\tau_n}
\]

Hole diffusion length:

\[
L_p =
\sqrt{D_p\tau_p}
\]

Using Einstein relation:

\[
L_n =
\sqrt{
\frac{kT}{q}\mu_n\tau_n
}
\]

\[
L_p =
\sqrt{
\frac{kT}{q}\mu_p\tau_p
}
\]

---

## Steady-state minority carrier diffusion equation

For excess minority electrons in p-type, no electric field:

\[
D_n\frac{d^2\Delta n}{dx^2}
-
\frac{\Delta n}{\tau_n}
=0
\]

For excess minority holes in n-type:

\[
D_p\frac{d^2\Delta p}{dx^2}
-
\frac{\Delta p}{\tau_p}
=0
\]

---

## Semi-infinite solution

If excess minority electrons are injected at \(x=0\) into semi-infinite p-type material:

\[
\Delta n(x)
=
\Delta n(0)e^{-x/L_n}
\]

If excess minority holes are injected at \(x=0\) into semi-infinite n-type material:

\[
\Delta p(x)
=
\Delta p(0)e^{-x/L_p}
\]

---

## Minority carrier diffusion current

For electrons:

\[
J_{n,\text{diff}}(x)
=
qD_n\frac{d\Delta n}{dx}
\]

If:

\[
\Delta n(x)=\Delta n(0)e^{-x/L_n}
\]

then:

\[
\frac{d\Delta n}{dx}
=
-\frac{\Delta n(0)}{L_n}e^{-x/L_n}
\]

so:

\[
J_{n,\text{diff}}(x)
=
-qD_n
\frac{\Delta n(0)}{L_n}
e^{-x/L_n}
\]

Magnitude:

\[
|J_{n,\text{diff}}(x)|
=
qD_n
\frac{\Delta n(0)}{L_n}
e^{-x/L_n}
\]

For holes:

\[
J_{p,\text{diff}}(x)
=
-qD_p\frac{d\Delta p}{dx}
\]

If:

\[
\Delta p(x)=\Delta p(0)e^{-x/L_p}
\]

then:

\[
J_{p,\text{diff}}(x)
=
qD_p
\frac{\Delta p(0)}{L_p}
e^{-x/L_p}
\]

---

# 7. PN Junction Electrostatics at Thermal Equilibrium

## Built-in potential

\[
V_{bi}
=
\frac{kT}{q}
\ln\left(
\frac{N_A N_D}{n_i^2}
\right)
\]

At 300 K:

\[
V_{bi}
\approx
0.0259
\ln\left(
\frac{N_A N_D}{n_i^2}
\right)
\]

---

## Built-in potential from band diagram

If using eV energy distances:

\[
qV_{bi}
=
E_g
-
(E_{Fp}-E_V)
-
(E_C-E_{Fn})
\]

Since eV divided by \(q\) gives volts numerically:

\[
V_{bi}
=
E_g
-
(E_{Fp}-E_V)
-
(E_C-E_{Fn})
\]

when all energies are in eV.

---

## Depletion approximation

In the depletion region:

- mobile electrons and holes are removed
- fixed ionized donors/acceptors remain

Charge density:

For p-side depletion region, \(-x_p < x < 0\):

\[
\rho(x)=-qN_A
\]

For n-side depletion region, \(0 < x < x_n\):

\[
\rho(x)=+qN_D
\]

Outside depletion region:

\[
\rho(x)=0
\]

---

## Charge neutrality

\[
N_Ax_p=N_Dx_n
\]

This means the depletion region extends farther into the more lightly doped side.

---

## Total depletion width

\[
W=x_p+x_n
\]

At equilibrium:

\[
W_0 =
\sqrt{
\frac{2\epsilon_s}{q}
V_{bi}
\left(
\frac{1}{N_A}
+
\frac{1}{N_D}
\right)
}
\]

---

## Depletion width on each side

\[
x_n =
\frac{N_A}{N_A+N_D}W
\]

\[
x_p =
\frac{N_D}{N_A+N_D}W
\]

Equivalent direct forms:

\[
x_n =
\sqrt{
\frac{2\epsilon_s}{q}
V_{bi}
\frac{N_A}{N_D(N_A+N_D)}
}
\]

\[
x_p =
\sqrt{
\frac{2\epsilon_s}{q}
V_{bi}
\frac{N_D}{N_A(N_A+N_D)}
}
\]

---

## One-sided junction approximations

For \(p^+n\), meaning \(N_A\gg N_D\):

\[
x_n\approx W
\]

\[
x_p\approx 0
\]

\[
W\approx
\sqrt{
\frac{2\epsilon_sV_{bi}}{qN_D}
}
\]

For \(pn^+\), meaning \(N_D\gg N_A\):

\[
x_p\approx W
\]

\[
x_n\approx 0
\]

\[
W\approx
\sqrt{
\frac{2\epsilon_sV_{bi}}{qN_A}
}
\]

---

## Electric field distribution

From Poisson’s equation:

\[
\frac{d\xi}{dx}
=
\frac{\rho}{\epsilon_s}
\]

For p-side depletion region:

\[
\xi(x)
=
-\frac{qN_A}{\epsilon_s}(x+x_p)
\]

For n-side depletion region:

\[
\xi(x)
=
\frac{qN_D}{\epsilon_s}(x-x_n)
\]

The maximum magnitude occurs at the metallurgical junction \(x=0\):

\[
|\xi_{\max}|
=
\frac{qN_Ax_p}{\epsilon_s}
=
\frac{qN_Dx_n}{\epsilon_s}
\]

Also:

\[
V_{bi}
=
\frac{1}{2}
|\xi_{\max}|W
\]

Therefore:

\[
|\xi_{\max}|
=
\frac{2V_{bi}}{W}
\]

---

## Potential from electric field

\[
V(x)-V(x_{\text{ref}})
=
-\int_{x_{\text{ref}}}^{x}\xi(x')\,dx'
\]

For potential at metallurgical junction relative to neutral p-region:

\[
V(0)
=
-\int_{-x_p}^{0}\xi(x)\,dx
\]

Using triangular area:

\[
V(0)=
\frac{1}{2}|\xi_{\max}|x_p
\]

For a one-sided \(p^+n\) junction, \(x_p\ll x_n\), so most of \(V_{bi}\) drops on the n-side.

---

# 8. PN Junction Under Applied Bias

## Junction potential under bias

Let \(V_A\) be applied voltage, positive for forward bias.

\[
V_{\text{junction}} =
V_{bi}-V_A
\]

Forward bias \(V_F>0\):

\[
V_{\text{junction}} =
V_{bi}-V_F
\]

Reverse bias \(V_R>0\):

\[
V_{\text{junction}} =
V_{bi}+V_R
\]

because reverse bias corresponds to \(V_A=-V_R\).

---

## Depletion width under bias

\[
W =
\sqrt{
\frac{2\epsilon_s}{q}
(V_{bi}-V_A)
\left(
\frac{1}{N_A}
+
\frac{1}{N_D}
\right)
}
\]

Forward bias:

\[
W_F =
\sqrt{
\frac{2\epsilon_s}{q}
(V_{bi}-V_F)
\left(
\frac{1}{N_A}
+
\frac{1}{N_D}
\right)
}
\]

Reverse bias:

\[
W_R =
\sqrt{
\frac{2\epsilon_s}{q}
(V_{bi}+V_R)
\left(
\frac{1}{N_A}
+
\frac{1}{N_D}
\right)
}
\]

---

## Depletion width split under bias

\[
x_n =
\frac{N_A}{N_A+N_D}W
\]

\[
x_p =
\frac{N_D}{N_A+N_D}W
\]

These ratios are unchanged by bias as long as the abrupt depletion approximation holds.

---

## Peak electric field under bias

\[
|\xi_{\max}|
=
\frac{qN_Dx_n}{\epsilon_s}
=
\frac{qN_Ax_p}{\epsilon_s}
\]

or:

\[
|\xi_{\max}|
=
\frac{2(V_{bi}-V_A)}{W}
\]

Forward bias lowers \(|\xi_{\max}|\).  
Reverse bias raises \(|\xi_{\max}|\).

---

## Space charge

Charge magnitude on n-side depletion region:

\[
|Q_n| =
qN_Dx_nA
\]

Charge magnitude on p-side depletion region:

\[
|Q_p| =
qN_Ax_pA
\]

Charge neutrality:

\[
|Q_n|=|Q_p|
\]

Signs:

\[
Q_n>0
\]

\[
Q_p<0
\]

---

# 9. Ideal Diode Equation and Diffusion Current

## Minority carrier concentrations at equilibrium

For p-side:

\[
n_{p0}
=
\frac{n_i^2}{N_A}
\]

For n-side:

\[
p_{n0}
=
\frac{n_i^2}{N_D}
\]

---

## Minority carrier boundary conditions under forward bias

At the p-side depletion edge:

\[
n_p(-x_p)
=
n_{p0}e^{qV_A/kT}
\]

Excess electron concentration:

\[
\Delta n_p(-x_p)
=
n_{p0}
\left(
e^{qV_A/kT}-1
\right)
\]

At the n-side depletion edge:

\[
p_n(x_n)
=
p_{n0}e^{qV_A/kT}
\]

Excess hole concentration:

\[
\Delta p_n(x_n)
=
p_{n0}
\left(
e^{qV_A/kT}-1
\right)
\]

---

## Diffusion lengths

\[
L_n =
\sqrt{D_n\tau_n}
\]

\[
L_p =
\sqrt{D_p\tau_p}
\]

---

## Electron diffusion current at p-side edge

\[
J_n(-x_p)
=
q
\frac{D_n}{L_n}
n_{p0}
\left(
e^{qV_A/kT}-1
\right)
\]

Using:

\[
n_{p0}=\frac{n_i^2}{N_A}
\]

\[
J_n(-x_p)
=
q
\frac{D_n}{L_n}
\frac{n_i^2}{N_A}
\left(
e^{qV_A/kT}-1
\right)
\]

---

## Hole diffusion current at n-side edge

\[
J_p(x_n)
=
q
\frac{D_p}{L_p}
p_{n0}
\left(
e^{qV_A/kT}-1
\right)
\]

Using:

\[
p_{n0}=\frac{n_i^2}{N_D}
\]

\[
J_p(x_n)
=
q
\frac{D_p}{L_p}
\frac{n_i^2}{N_D}
\left(
e^{qV_A/kT}-1
\right)
\]

---

## Total ideal diode current density

\[
J =
J_n+J_p
\]

\[
J =
q
\left[
\frac{D_n}{L_n}
\frac{n_i^2}{N_A}
+
\frac{D_p}{L_p}
\frac{n_i^2}{N_D}
\right]
\left(
e^{qV_A/kT}-1
\right)
\]

Define saturation current density:

\[
J_S =
q
\left[
\frac{D_n}{L_n}
\frac{n_i^2}{N_A}
+
\frac{D_p}{L_p}
\frac{n_i^2}{N_D}
\right]
\]

Then:

\[
J =
J_S
\left(
e^{qV_A/kT}-1
\right)
\]

---

## Total diode current

\[
I=AJ
\]

\[
I =
Aq
\left[
\frac{D_n}{L_n}
\frac{n_i^2}{N_A}
+
\frac{D_p}{L_p}
\frac{n_i^2}{N_D}
\right]
\left(
e^{qV_A/kT}-1
\right)
\]

Define:

\[
I_S=AJ_S
\]

Then:

\[
I=
I_S
\left(
e^{qV_A/kT}-1
\right)
\]

---

## Doping effect on diode current

Since:

\[
J_S
\propto
\frac{1}{N_A}
+
\frac{1}{N_D}
\]

in the weighted diffusion sense, increasing doping on one side usually reduces the minority carrier concentration on that side and can reduce that side’s diffusion current contribution.

For example:

\[
n_{p0}=\frac{n_i^2}{N_A}
\]

so increasing \(N_A\) lowers injected electron contribution from the p-side.

\[
p_{n0}=\frac{n_i^2}{N_D}
\]

so increasing \(N_D\) lowers injected hole contribution from the n-side.

---

## Material effect on diode current

Because:

\[
J_S \propto n_i^2
\]

a material with smaller intrinsic carrier concentration has much smaller diode current at the same forward bias.

GaAs has larger bandgap than Si, so \(n_i\) is much smaller.  
Therefore, for the same diode structure and same forward bias, GaAs generally gives much smaller current.

---

# 10. PN Junction Capacitance, Storage Capacitance, and Breakdown

## Depletion capacitance

Definition:

\[
C_j =
\frac{dQ}{dV}
\]

Using depletion approximation:

\[
C_j =
\frac{\epsilon_s A}{W}
\]

Capacitance per unit area:

\[
C_j' =
\frac{C_j}{A}
=
\frac{\epsilon_s}{W}
\]

---

## Abrupt junction depletion capacitance

\[
W =
\sqrt{
\frac{2\epsilon_s}{q}
(V_{bi}+V_R)
\left(
\frac{1}{N_A}
+
\frac{1}{N_D}
\right)
}
\]

Therefore:

\[
C_j =
A
\sqrt{
\frac{q\epsilon_s}
{2(V_{bi}+V_R)}
\frac{N_A N_D}{N_A+N_D}
}
\]

Capacitance per unit area:

\[
C_j' =
\sqrt{
\frac{q\epsilon_s}
{2(V_{bi}+V_R)}
\frac{N_A N_D}{N_A+N_D}
}
\]

---

## One-sided abrupt junction capacitance

For \(p^+n\), \(N_A\gg N_D\):

\[
W\approx
\sqrt{
\frac{2\epsilon_s(V_{bi}+V_R)}
{qN_D}
}
\]

\[
C_j =
A
\sqrt{
\frac{q\epsilon_s N_D}
{2(V_{bi}+V_R)}
}
\]

Therefore:

\[
\frac{1}{C_j^2}
=
\frac{2(V_{bi}+V_R)}
{q\epsilon_s A^2N_D}
\]

This is the core C-V extraction equation.

---

## C-V extraction from two measurements

For one-sided junction:

\[
\frac{1}{C_1^2}
=
K(V_{bi}+V_{R1})
\]

\[
\frac{1}{C_2^2}
=
K(V_{bi}+V_{R2})
\]

where:

\[
K=
\frac{2}
{q\epsilon_sA^2N_D}
\]

Take ratio:

\[
\frac{C_2^2}{C_1^2}
=
\frac{V_{bi}+V_{R1}}
{V_{bi}+V_{R2}}
\]

or:

\[
\frac{1/C_1^2}{1/C_2^2}
=
\frac{V_{bi}+V_{R1}}
{V_{bi}+V_{R2}}
\]

Solve for \(V_{bi}\), then use:

\[
N_D =
\frac{2(V_{bi}+V_R)C_j^2}
{q\epsilon_sA^2}
\]

---

## Depletion capacitance trend

\[
C_j \propto \frac{1}{\sqrt{V_{bi}+V_R}}
\]

As reverse bias increases:

- depletion width increases
- capacitance decreases

---

## Storage or diffusion capacitance

Under forward bias, stored minority carrier charge increases exponentially.

General definition:

\[
C_D =
\frac{dQ_{\text{stored}}}{dV}
\]

For ideal diode diffusion charge, a useful approximation is:

\[
C_D \approx
\tau_T
\frac{dI}{dV}
\]

For ideal diode:

\[
I =
I_S e^{qV/kT}
\]

when forward bias is large enough that \(-1\) is negligible.

Then:

\[
\frac{dI}{dV}
=
\frac{q}{kT}I
\]

so:

\[
C_D
\approx
\tau_T
\frac{qI}{kT}
\]

The exact lifetime factor depends on whether electron or hole storage dominates.

---

## Peak electric field and breakdown-style constraints

Peak field:

\[
|\xi_{\max}|
=
\frac{2(V_{bi}+V_R)}{W}
\]

For one-sided \(p^+n\):

\[
W\approx
\sqrt{
\frac{2\epsilon_s(V_{bi}+V_R)}
{qN_D}
}
\]

so:

\[
|\xi_{\max}|
=
\sqrt{
\frac{2qN_D(V_{bi}+V_R)}
{\epsilon_s}
}
\]

If a maximum field \(\xi_{\text{crit}}\) is specified:

\[
\xi_{\text{crit}}^2
=
\frac{2qN_D(V_{bi}+V_R)}
{\epsilon_s}
\]

Solving for \(N_D\):

\[
N_D =
\frac{\epsilon_s\xi_{\text{crit}}^2}
{2q(V_{bi}+V_R)}
\]

For thermal equilibrium with \(V_R=0\):

\[
N_D =
\frac{\epsilon_s\xi_{\max}^2}
{2qV_{bi}}
\]

for one-sided \(p^+n\).

---

# 11. BJT and LED Band Diagrams

## BJT forward-active mode

For an \(n^{++}p^+n\) BJT in forward-active mode:

- emitter-base junction is forward biased
- collector-base junction is reverse biased
- electrons are injected from emitter into base
- base is thin, so many electrons diffuse across it
- collector reverse bias sweeps electrons into collector

Band diagram features:

- emitter Fermi level split under bias
- lowered emitter-base barrier
- high barrier/field at collector-base junction
- conduction band slopes assist carrier collection

---

## BJT current gain intuition

Emitter injection efficiency is high when emitter doping is much larger than base doping.

Thin base reduces recombination.

Large collector-base field improves collection.

---

## LED forward bias

For an LED under forward bias:

- pn junction barrier is lowered
- electrons are injected into p-side
- holes are injected into n-side
- recombination occurs in active region
- photon energy is approximately bandgap

\[
E_{\text{photon}}\approx E_g
\]

\[
\lambda\approx \frac{hc}{E_g}
\]

In convenient units:

\[
\lambda(\text{nm})
\approx
\frac{1240}{E_g(\text{eV})}
\]

Direct bandgap semiconductors are efficient LEDs because radiative recombination can conserve momentum without needing phonons.

---

# 12. Metal-Semiconductor Contacts and Schottky Barriers

## Work function

Work function:

\[
\Phi =
\frac{E_{\text{vac}}-E_F}{q}
\]

It is the energy required to remove an electron from the material to vacuum.

---

## Electron affinity

Electron affinity:

\[
\chi_s =
\frac{E_{\text{vac}}-E_C}{q}
\]

For silicon, a common value is:

\[
q\chi_s \approx 4.05\,\text{eV}
\]

---

## Semiconductor work function for n-type semiconductor

\[
q\Phi_s =
q\chi_s + (E_C-E_F)
\]

or in volts/eV numerically:

\[
\Phi_s =
\chi_s + \frac{E_C-E_F}{q}
\]

If \(E_C-E_F\) is given in eV:

\[
\Phi_s =
\chi_s + (E_C-E_F)
\]

---

## Semiconductor work function for p-type semiconductor

\[
q\Phi_s =
q\chi_s + E_g - (E_F-E_V)
\]

Equivalently, since:

\[
E_C-E_F =
E_g-(E_F-E_V)
\]

\[
q\Phi_s =
q\chi_s + (E_C-E_F)
\]

This formula is general if \(E_C-E_F\) is known.

---

## Schottky barrier height for n-type semiconductor

Ideal n-type Schottky barrier:

\[
\Phi_{Bn}
=
\Phi_m-\chi_s
\]

In energy form:

\[
q\Phi_{Bn}
=
q\Phi_m-q\chi_s
\]

---

## Built-in voltage for n-type Schottky contact

\[
V_{bi}
=
\Phi_{Bn}
-
\frac{E_C-E_F}{q}
\]

If energies are in eV:

\[
V_{bi}
=
\Phi_{Bn}
-
(E_C-E_F)
\]

---

## Rectifying vs ohmic contact intuition

For n-type semiconductor:

- large barrier to electron flow \(\Rightarrow\) rectifying Schottky contact
- very small or negative barrier, or heavy tunneling due to high doping \(\Rightarrow\) ohmic contact

For ideal n-type contact:

\[
\Phi_m > \Phi_s
\]

usually produces upward band bending and rectifying behavior.

\[
\Phi_m < \Phi_s
\]

usually produces downward band bending and more ohmic-like behavior.

Always justify using band diagram and carrier flow.

---

## Schottky contact under bias

Forward bias lowers the barrier seen by majority carriers.

Reverse bias increases depletion width and strengthens the field.

For ideal n-type Schottky diode:

\[
V_{\text{barrier}} =
V_{bi}-V_A
\]

where \(V_A>0\) is forward bias.

---

# 13. MOS Capacitor

## Oxide capacitance per unit area

\[
C_{ox}' =
\frac{\epsilon_{ox}}{t_{ox}}
\]

where:

\[
\epsilon_{ox}
=
\epsilon_{r,ox}\epsilon_0
\]

For \(\text{SiO}_2\):

\[
\epsilon_{r,ox}\approx 3.9
\]

---

## Flat-band voltage

\[
V_{FB}
=
\Phi_{ms}
-
\frac{Q_{ss}'}{C_{ox}'}
\]

where:

\[
\Phi_{ms}=
\Phi_m-\Phi_s
\]

If ideal MOS and no oxide/interface charge:

\[
Q_{ss}'=0
\]

If also metal and semiconductor work functions are same:

\[
\Phi_{ms}=0
\]

Therefore:

\[
V_{FB}=0
\]

---

## p-type MOS capacitor regimes

For an ideal MOS capacitor on p-type Si:

### Thermal equilibrium

If no applied bias and ideal work function alignment:

\[
V_G=0
\]

Bands are flat if \(V_{FB}=0\).

---

### Accumulation

For p-type substrate, accumulation occurs when gate voltage is negative relative to substrate:

\[
V_G < V_{FB}
\]

Holes accumulate near the oxide-semiconductor interface.

Band diagram:

- bands bend upward near surface
- valence band moves closer to Fermi level at surface
- hole concentration increases at surface

---

### Depletion

For p-type substrate:

\[
V_G > V_{FB}
\]

but not large enough for strong inversion.

Holes are repelled from the surface, leaving fixed ionized acceptors.

Band diagram:

- bands bend downward near surface
- depletion region forms

---

### Inversion

For p-type substrate, strong positive gate voltage creates electron inversion layer.

Strong inversion condition:

\[
\psi_s \approx 2\phi_F
\]

where:

\[
\phi_F =
\frac{kT}{q}
\ln\left(
\frac{N_A}{n_i}
\right)
\]

At inversion:

- electrons become abundant at surface
- surface behaves n-type
- MOSFET channel can form

---

## Threshold voltage for p-type substrate

For ideal NMOS-like threshold:

\[
V_T
=
V_{FB}
+
2\phi_F
+
\frac{|Q_{d,\max}'|}{C_{ox}'}
\]

Maximum depletion charge:

\[
|Q_{d,\max}'|
=
\sqrt{
4\epsilon_s qN_A\phi_F
}
\]

So:

\[
V_T
=
V_{FB}
+
2\phi_F
+
\frac{
\sqrt{
4\epsilon_s qN_A\phi_F
}
}
{C_{ox}'}
\]

---

## Maximum depletion width at threshold

\[
W_{d,\max}
=
\sqrt{
\frac{4\epsilon_s\phi_F}
{qN_A}
}
\]

Depletion charge:

\[
|Q_{d,\max}'|
=
qN_AW_{d,\max}
\]

which gives:

\[
|Q_{d,\max}'|
=
\sqrt{
4\epsilon_s qN_A\phi_F
}
\]

---

# 14. Semiconductor Scaling, MOSFET Intuition, and Compute

## MOSFET channel formation

For p-type substrate NMOS:

- gate voltage positive
- holes depleted from surface
- enough positive voltage creates electron inversion channel
- source/drain electrons can conduct through channel

At threshold:

\[
\psi_s \approx 2\phi_F
\]

---

## Gate oxide scaling

Oxide capacitance per unit area:

\[
C_{ox}'=
\frac{\epsilon_{ox}}{t_{ox}}
\]

Thinner oxide:

\[
t_{ox}\downarrow
\Rightarrow
C_{ox}'\uparrow
\]

Higher oxide capacitance improves electrostatic gate control.

---

## Compute-relevant intuition

Switching energy roughly scales like:

\[
E_{\text{switch}}
\sim
CV^2
\]

Dynamic power:

\[
P_{\text{dyn}}
\sim
\alpha CV^2f
\]

where:

- \(\alpha\): activity factor
- \(C\): switched capacitance
- \(V\): supply voltage
- \(f\): clock frequency

Physical meaning:

- lower capacitance reduces energy
- lower voltage strongly reduces energy
- higher frequency increases power
- semiconductor scaling is deeply tied to capacitance and electrostatics

---

## Delay intuition

Simple RC delay:

\[
\tau_{RC}\sim RC
\]

Higher mobility helps current drive.

Better gate control helps reduce leakage and improve switching.

---

# 15. From Semiconductor Physics to AI Accelerators

## Why this course matters for AI compute

AI accelerators depend on transistor-level physics through:

- carrier mobility
- threshold voltage
- leakage
- capacitance
- power density
- interconnect delay
- thermal limits
- device scaling

---

## Current drive intuition

A transistor is not just a digital switch; physically it controls carrier flow.

Better mobility:

\[
\mu \uparrow
\Rightarrow
v_d\uparrow
\Rightarrow
I_{\text{drive}}\uparrow
\]

Better drive current can support faster switching or lower operating voltage.

---

## Capacitance and energy

Each logic transition costs approximately:

\[
E\sim CV^2
\]

Large chips have enormous numbers of switching nodes, so tiny capacitances matter.

---

## Thermal and power limits

Power density limits modern chips.

\[
P\sim \alpha CV^2f
\]

Even if transistors become smaller, heat removal constrains system performance.

---

## Memory and interconnect

Modern AI systems are often limited not only by compute, but by moving data.

Semiconductor physics connects to:

- SRAM cell scaling
- DRAM capacitor leakage
- interconnect RC delay
- HBM bandwidth
- power delivery
- signal integrity

---

# 16. EE2103 Problem-Solving Checklist

## Carrier statistics problems

1. Identify material and temperature.
2. Write known \(N_A\), \(N_D\), \(n_i\), \(N_C\), \(N_V\).
3. Decide intrinsic, n-type, p-type, or compensated.
4. Use charge neutrality and mass action.
5. Calculate \(n_0\), \(p_0\).
6. Use Boltzmann formulas for Fermi level.

---

## Transport problems

1. Identify whether current comes from drift, diffusion, or both.
2. Write:

\[
J_n =
qn\mu_n\xi
+
qD_n\frac{dn}{dx}
\]

\[
J_p =
qp\mu_p\xi
-
qD_p\frac{dp}{dx}
\]

3. Differentiate concentration carefully.
4. Convert all distances to cm.
5. Use Einstein relation if needed.
6. Check signs and physical direction.

---

## Non-equilibrium problems

1. Identify majority and minority carrier.
2. Use:

\[
\Delta n_{\text{ss}}=G_L\tau_n
\]

or:

\[
\Delta p_{\text{ss}}=G_L\tau_p
\]

3. Check low-level injection:

\[
\Delta \text{minority} < 0.1\times \text{majority}
\]

4. For light off:

\[
\Delta(t)=\Delta(0)e^{-t/\tau}
\]

5. For current transient, plug \(\Delta(t)\) into conductivity.

---

## PN junction electrostatics problems

1. Compute:

\[
V_{bi}=
\frac{kT}{q}
\ln\left(
\frac{N_A N_D}{n_i^2}
\right)
\]

2. For bias, replace \(V_{bi}\) with \(V_{bi}-V_A\).
3. Compute:

\[
W =
\sqrt{
\frac{2\epsilon_s}{q}
(V_{bi}-V_A)
\left(
\frac{1}{N_A}
+
\frac{1}{N_D}
\right)
}
\]

4. Split width:

\[
x_n =
\frac{N_A}{N_A+N_D}W
\]

\[
x_p =
\frac{N_D}{N_A+N_D}W
\]

5. Compute field:

\[
|\xi_{\max}|=
\frac{2(V_{bi}-V_A)}{W}
\]

6. Remember: depletion mostly lies in lightly doped side.

---

## Diode current problems

1. Compute minority concentrations:

\[
n_{p0}=\frac{n_i^2}{N_A}
\]

\[
p_{n0}=\frac{n_i^2}{N_D}
\]

2. Compute diffusion lengths:

\[
L_n=\sqrt{D_n\tau_n}
\]

\[
L_p=\sqrt{D_p\tau_p}
\]

3. Compute current:

\[
I =
Aq
\left[
\frac{D_n}{L_n}
\frac{n_i^2}{N_A}
+
\frac{D_p}{L_p}
\frac{n_i^2}{N_D}
\right]
\left(
e^{qV_A/kT}-1
\right)
\]

4. Convert to mA if needed:

\[
1\,\text{A}=1000\,\text{mA}
\]

---

## Capacitance problems

1. Identify one-sided or general abrupt junction.
2. Use:

\[
C_j=\frac{\epsilon_sA}{W}
\]

3. For one-sided C-V extraction:

\[
\frac{1}{C_j^2}
=
\frac{2(V_{bi}+V_R)}
{q\epsilon_s A^2N_D}
\]

4. Use two capacitance measurements to solve \(V_{bi}\).
5. Then solve for doping.

---

## Schottky/MOS problems

For Schottky:

1. Find semiconductor work function:

\[
\Phi_s=\chi_s+(E_C-E_F)
\]

2. Find barrier:

\[
\Phi_{Bn}=\Phi_m-\chi_s
\]

3. Find built-in voltage:

\[
V_{bi}=\Phi_{Bn}-(E_C-E_F)
\]

4. Draw band diagram with Fermi levels aligned at equilibrium.

For MOS:

1. Identify substrate type.
2. For p-type:
   - negative gate \(\Rightarrow\) accumulation
   - small positive gate \(\Rightarrow\) depletion
   - large positive gate \(\Rightarrow\) inversion
3. For ideal work-function matching:

\[
V_{FB}=0
\]

4. Strong inversion roughly when:

\[
\psi_s=2\phi_F
\]

---

# 17. Common Mistakes

## Mistake 1 — Mixing cm and meters

Most EE2103 semiconductor formulas use:

- concentration in \(\text{cm}^{-3}\)
- distance in cm
- mobility in \(\text{cm}^2/\text{V s}\)
- diffusion coefficient in \(\text{cm}^2/\text{s}\)
- permittivity in \(\text{F/cm}\)

Keep everything in cm unless the problem forces SI.

---

## Mistake 2 — Forgetting that \(kT/q=0.0259\) V at 300 K

Use:

\[
\frac{kT}{q}=0.0259\,\text{V}
\]

At 300 K.

If energy is in eV:

\[
kT=0.0259\,\text{eV}
\]

---

## Mistake 3 — Using \(n_i=10^{10}\) when problem says \(1.5\times10^{10}\)

Always use the value given in the problem.

---

## Mistake 4 — Forgetting depletion width lies mostly in lightly doped side

If:

\[
N_A\gg N_D
\]

then:

\[
x_n\gg x_p
\]

because:

\[
N_Ax_p=N_Dx_n
\]

---

## Mistake 5 — Wrong sign for diffusion current

Electrons:

\[
J_{n,\text{diff}}=
qD_n\frac{dn}{dx}
\]

Holes:

\[
J_{p,\text{diff}}=
-qD_p\frac{dp}{dx}
\]

The signs are different.

---

## Mistake 6 — Confusing forward and reverse bias in depletion width

Forward bias:

\[
V_{bi}-V_F
\]

Reverse bias:

\[
V_{bi}+V_R
\]

---

## Mistake 7 — Treating Schottky barrier height and built-in voltage as identical

For n-type Schottky:

\[
\Phi_{Bn}=\Phi_m-\chi_s
\]

but:

\[
V_{bi}=\Phi_{Bn}-(E_C-E_F)
\]

They are not the same unless \(E_C-E_F=0\), which is not generally true.

---

## Mistake 8 — Forgetting area when converting current density to current

\[
I=JA
\]

If \(J\) is in \(\text{A/cm}^2\) and \(A\) is in \(\text{cm}^2\), current is in A.

---

# 18. High-Yield EE2103 Formula List

These are the formulas to memorize cold.

\[
np=n_i^2
\]

\[
p_0+N_D=n_0+N_A
\]

\[
f(E)=
\frac{1}
{1+\exp((E-E_F)/kT)}
\]

\[
n_0 =
N_Ce^{-(E_C-E_F)/kT}
\]

\[
p_0 =
N_Ve^{-(E_F-E_V)/kT}
\]

\[
E_C-E_F =
kT\ln\left(\frac{N_C}{n_0}\right)
\]

\[
E_F-E_V =
kT\ln\left(\frac{N_V}{p_0}\right)
\]

\[
E_F-E_i =
kT\ln\left(\frac{n_0}{n_i}\right)
\]

\[
\sigma=
q(n\mu_n+p\mu_p)
\]

\[
\rho=
\frac{1}{q(n\mu_n+p\mu_p)}
\]

\[
J_n=
qn\mu_n\xi
+
qD_n\frac{dn}{dx}
\]

\[
J_p=
qp\mu_p\xi
-
qD_p\frac{dp}{dx}
\]

\[
D=
\frac{kT}{q}\mu
\]

\[
\Delta(t)=\Delta(0)e^{-t/\tau}
\]

\[
L=
\sqrt{D\tau}
\]

\[
V_{bi}=
\frac{kT}{q}
\ln\left(\frac{N_A N_D}{n_i^2}\right)
\]

\[
W =
\sqrt{
\frac{2\epsilon_s}{q}
(V_{bi}-V_A)
\left(
\frac{1}{N_A}
+
\frac{1}{N_D}
\right)
}
\]

\[
x_n =
\frac{N_A}{N_A+N_D}W
\]

\[
x_p =
\frac{N_D}{N_A+N_D}W
\]

\[
|\xi_{\max}|=
\frac{2(V_{bi}-V_A)}{W}
\]

\[
I =
Aq
\left[
\frac{D_n}{L_n}
\frac{n_i^2}{N_A}
+
\frac{D_p}{L_p}
\frac{n_i^2}{N_D}
\right]
\left(
e^{qV_A/kT}-1
\right)
\]

\[
C_j=\frac{\epsilon_sA}{W}
\]

\[
\frac{1}{C_j^2}
=
\frac{2(V_{bi}+V_R)}
{q\epsilon_s A^2N_D}
\quad
\text{for one-sided }p^+n
\]

\[
\Phi_s=
\chi_s+(E_C-E_F)
\]

\[
\Phi_{Bn}=
\Phi_m-\chi_s
\]

\[
C_{ox}'=
\frac{\epsilon_{ox}}{t_{ox}}
\]

\[
V_T=
V_{FB}
+
2\phi_F
+
\frac{|Q_{d,\max}'|}{C_{ox}'}
\]