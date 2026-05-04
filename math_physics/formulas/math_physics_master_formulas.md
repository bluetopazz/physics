1. Taylor Expansions and Asymptotics
Taylor series

For a smooth function expanded about x = a:

f(x)=
n=0
∑
∞
	​

n!
f
(n)
(a)
	​

(x−a)
n

Maclaurin series is the special case a = 0:

f(x)=
n=0
∑
∞
	​

n!
f
(n)
(0)
	​

x
n
Common expansions
e
x
=1+x+
2!
x
2
	​

+
3!
x
3
	​

+⋯
sinx=x−
3!
x
3
	​

+
5!
x
5
	​

−
7!
x
7
	​

+⋯
cosx=1−
2!
x
2
	​

+
4!
x
4
	​

−
6!
x
6
	​

+⋯
1+ϵ
1
	​

=1−ϵ+ϵ
2
−ϵ
3
+⋯,∣ϵ∣<1
(1+ϵ)
p
=1+pϵ+
2
p(p−1)
	​

ϵ
2
+⋯
Small-angle approximations

Lowest order:

sinx≈x
cosx≈1−
2
x
2
	​

tanx≈x

For cotangent:

cotx=
sinx
cosx
	​

≈
x
1
	​

−
3
x
	​

−
45
x
3
	​

+⋯
Big-O notation
f(x)=g(x)+O(x
n
)

means the error is of order x^n or smaller near the expansion point.

Asymptotic expansion template
1. Start with an exact expression.
2. Identify the small parameter ε.
3. Rewrite the expression in terms of ε.
4. Taylor expand in ε.
5. Keep the lowest nonzero term.
6. Interpret the scaling.

Example small parameters:

ϵ=
r
d
	​

,ϵ=
L
x
	​

,ϵ=
ω
0
	​

γ
	​

2. Electric Multipoles
Point charge potential
V=
r
kq
	​


where

k=
4πϵ
0
	​

1
	​

Dipole on the x-axis

Charges:

+q at x = +d/2
-q at x = -d/2

Exact potential at point (x,y):

V(x,y)=kq[
(x−d/2)
2
+y
2
	​

1
	​

−
(x+d/2)
2
+y
2
	​

1
	​

]

For r >> d, with x = r cosθ, lowest nonzero term:

V
dipole
	​

≈
r
2
kqdcosθ
	​


Dipole moment:

p
	​

=qΔ
r

Dipole potential:

V
dipole
	​

=
r
2
k
p
	​

⋅
r
^
	​

Linear quadrupole

Charges:

-q at x = -d
+2q at x = 0
-q at x = +d

Potential on x-axis for x >> d:

V(x)=kq[
x
2
	​

−
x−d
1
	​

−
x+d
1
	​

]

Using

x±d
1
	​

=
x
1
	​

1±d/x
1
	​


lowest nonzero term:

V
quad
	​

≈−
x
3
2kqd
2
	​

Multipole scaling trend

For a localized charge distribution:

monopole    ~ 1/r
dipole      ~ 1/r^2
quadrupole  ~ 1/r^3
octopole    ~ 1/r^4

If lower moments cancel, go to the next order.

3. Complex Numbers
Cartesian and polar form
z=x+iy
z=re
iθ

where

r=∣z∣=
x
2
+y
2
	​

θ=argz
x=rcosθ,y=rsinθ
Euler's formula
e
iθ
=cosθ+isinθ
Complex conjugate
z
∗
=x−iy
zz
∗
=∣z∣
2
=x
2
+y
2
Product

Cartesian:

(x
1
	​

+iy
1
	​

)(x
2
	​

+iy
2
	​

)=(x
1
	​

x
2
	​

−y
1
	​

y
2
	​

)+i(x
1
	​

y
2
	​

+x
2
	​

y
1
	​

)

Polar:

z
1
	​

z
2
	​

=r
1
	​

r
2
	​

e
i(θ
1
	​

+θ
2
	​

)
Quotient
z
2
	​

z
1
	​

	​

=
r
2
	​

r
1
	​

	​

e
i(θ
1
	​

−θ
2
	​

)

Cartesian:

x
2
	​

+iy
2
	​

x
1
	​

+iy
1
	​

	​

=
x
2
2
	​

+y
2
2
	​

(x
1
	​

+iy
1
	​

)(x
2
	​

−iy
2
	​

)
	​

Powers
z
n
=r
n
e
inθ
De Moivre's formula
(cosθ+isinθ)
n
=cos(nθ)+isin(nθ)
Roots of complex numbers

If

z=re
iθ

then the n distinct nth roots are

w
k
	​

=r
1/n
e
i(θ+2πk)/n
,k=0,1,…,n−1
Complex logarithm
lnz=ln∣z∣+iArg(z)+2πik,k∈Z

The logarithm is multivalued because phase is multivalued.

4. Complex Oscillations
Complex ansatz

For oscillatory motion:

z(t)=Ae
iΩt

where

Ω=ω+iΓ

Then

z(t)=Ae
i(ω+iΓ)t
=Ae
−Γt
e
iωt

If

A=A
0
	​

e
iϕ
0
	​


then

z(t)=A
0
	​

e
−Γt
e
i(ωt+ϕ
0
	​

)

The physical displacement is usually

x(t)=Rez(t)

For decaying motion:

Γ>0
Damped harmonic oscillator

Equation:

m
x
¨
=−mω
0
2
	​

x−2mγ
x
˙

or

x
¨
+2γ
x
˙
+ω
0
2
	​

x=0

Complex ansatz:

z(t)=Ae
iΩt

Derivatives:

z
˙
=iΩAe
iΩt
z
¨
=−Ω
2
Ae
iΩt

Plugging in:

−Ω
2
+2iγΩ+ω
0
2
	​

=0

Solutions:

Ω=iγ±
ω
0
2
	​

−γ
2
	​

Damping regimes

Underdamped:

0<γ<ω
0
	​

x(t)=A
0
	​

e
−γt
cos(
ω
~
t+ϕ)

where

ω
~
=
ω
0
2
	​

−γ
2
	​


Critically damped:

γ=ω
0
	​

x(t)=(C
1
	​

+C
2
	​

t)e
−γt

Overdamped:

γ>ω
0
	​

x(t)=C
1
	​

e
(−γ+
γ
2
−ω
0
2
	​

	​

)t
+C
2
	​

e
(−γ−
γ
2
−ω
0
2
	​

	​

)t
5. Vector Spaces

A vector space is a set closed under:

1. vector addition
2. scalar multiplication

and satisfying the vector space axioms.

Linear combination
a
v
+b
w
Span
span{
v
1
	​

,…,
v
n
	​

}={
i
∑
	​

c
i
	​

v
i
	​

}
Linear independence

A set is linearly independent if

i
∑
	​

c
i
	​

v
i
	​

=
0

implies

c
i
	​

=0∀i
Basis

A basis is a linearly independent spanning set.

Dimension

The dimension of a vector space is the number of vectors in a basis.

Subspace test

A subset W ⊂ V is a subspace if:

1. zero vector is in W
2. W is closed under addition
3. W is closed under scalar multiplication

Equivalently:

a
w
1
	​

+b
w
2
	​

∈W

for all

w
1
	​

,
w
2
	​

∈W

and scalars a,b.

6. Dual Vector Spaces

A dual vector is a linear map from vectors to scalars:

α:V→R

or

α:V→C

Linearity:

α(a
v
+b
w
)=aα(
v
)+bα(
w
)

The dual space:

V
∗
={α:V→F∣α is linear}

For V = R^3, a dual vector can be represented as a row vector:

α=(
a
x
	​

	​

a
y
	​

	​

a
z
	​

	​

)

acting on

v
=
	​

v
x
	​

v
y
	​

v
z
	​

	​

	​


by

α(
v
)=a
x
	​

v
x
	​

+a
y
	​

v
y
	​

+a
z
	​

v
z
	​


Coordinate-picking duals:

β
x
	​

(
v
)=v
x
	​

β
y
	​

(
v
)=v
y
	​

β
z
	​

(
v
)=v
z
	​

7. Inner Products and Orthogonality
Real inner product
v
⋅
w
=
i
∑
	​

v
i
	​

w
i
	​

Complex inner product

Physics convention usually conjugates the first vector:

v
⋅
w
=
v
†
w
=
i
∑
	​

v
i
∗
	​

w
i
	​

Norm
∥
v
∥=
v
⋅
v
	​

Orthogonality
v
⋅
w
=0
Orthonormality
e
^
i
	​

⋅
e
^
j
	​

=δ
ij
	​

Projection onto a unit vector
proj
e
^
	​

v
=(
e
^
⋅
v
)
e
^
Projection onto an orthonormal basis
v
proj
	​

=
i
∑
	​

(
e
^
i
	​

⋅
v
)
e
^
i
	​

Expansion in an orthonormal basis
v
=
i
∑
	​

c
i
	​

e
^
i
	​


where

c
i
	​

=
e
^
i
	​

⋅
v
Function inner product on [0,L]
f
	​

⋅
g
	​

=∫
0
L
	​

f(x)g(x)dx

For complex functions:

f
	​

⋅
g
	​

=∫
0
L
	​

f
∗
(x)g(x)dx
8. Gram-Schmidt Procedure

Given linearly independent vectors:

v
1
	​

,
v
2
	​

,…,
v
n
	​


Construct orthonormal vectors:

u
1
	​

=
v
1
	​

e
^
1
	​

=
∥
u
1
	​

∥
u
1
	​

	​


For the second:

u
2
	​

=
v
2
	​

−(
e
^
1
	​

⋅
v
2
	​

)
e
^
1
	​

e
^
2
	​

=
∥
u
2
	​

∥
u
2
	​

	​


General step:

u
k
	​

=
v
k
	​

−
j=1
∑
k−1
	​

(
e
^
j
	​

⋅
v
k
	​

)
e
^
j
	​

e
^
k
	​

=
∥
u
k
	​

∥
u
k
	​

	​

9. Index Notation

Einstein summation convention:

Repeated indices are summed over.
Kronecker delta
δ
ij
	​

={
1,
0,
	​

i=j
i

=j
	​


Identity action:

δ
ij
	​

v
j
	​

=v
i
	​

Dot product
A
⋅
B
=A
i
	​

B
i
	​

=δ
ij
	​

A
i
	​

B
j
	​

Levi-Civita symbol in 3D
ϵ
ijk
	​

=
⎩
⎨
⎧
	​

+1,
−1,
0,
	​

(ijk) even permutation of (123)
(ijk) odd permutation of (123)
any repeated index
	​

Cross product
(
A
×
B
)
i
	​

=ϵ
ijk
	​

A
j
	​

B
k
	​

Important contraction identity
ϵ
ijk
	​

ϵ
klm
	​

=δ
il
	​

δ
jm
	​

−δ
im
	​

δ
jl
	​


Equivalent form:

ϵ
ijk
	​

ϵ
mnk
	​

=δ
im
	​

δ
jn
	​

−δ
in
	​

δ
jm
	​

Vector triple product
A
×(
B
×
C
)=(
A
⋅
C
)
B
−(
A
⋅
B
)
C
Lagrange identity
∣
A
×
B
∣
2
=∣
A
∣
2
∣
B
∣
2
−(
A
⋅
B
)
2
10. Vector Calculus in Index Notation

Gradient:

(∇f)
i
	​

=∂
i
	​

f

Divergence:

∇⋅
v
=∂
i
	​

v
i
	​


Curl:

(∇×
v
)
i
	​

=ϵ
ijk
	​

∂
j
	​

v
k
	​


Laplacian of scalar:

∇
2
f=∂
i
	​

∂
i
	​

f

Curl of gradient:

∇×(∇f)=
0

Divergence of curl:

∇⋅(∇×
A
)=0

Curl of curl:

∇×(∇×
A
)=∇(∇⋅
A
)−∇
2
A
11. Matrices and Linear Transformations

A matrix represents a linear map:

M:V→W

Linearity:

M(a
v
+b
w
)=aM
v
+bM
w
Matrix multiplication

If

C=AB

then

C
ij
	​

=A
ik
	​

B
kj
	​

Matrix equation
A
x
=
b
Homogeneous equation
A
x
=
0
Augmented matrix
(A∣
b
)
12. Image, Kernel, Rank, Nullity
Image
ImM={
w
∈W:
w
=M
v
 for some 
v
∈V}

The image is the set of reachable outputs.

Kernel
kerM={
v
∈V:M
v
=
0
}

The kernel is the set of inputs killed by the map.

Rank
rankM=dim(ImM)
Nullity
nullityM=dim(kerM)
Rank-nullity theorem

For

M:V→W
rankM+nullityM=dimV
Column space

For a matrix M, the image equals the span of its columns:

ImM=span{columns of M}
Solution set structure

If

M
v
0
	​

=
w

and

k
∈kerM

then

M(
v
0
	​

+
k
)=
w

General solution:

v
=
v
0
	​

+kerM
13. Row Reduction and Linear Systems

For

A
x
=
b

use the augmented matrix:

(A∣
b
)

Classification:

rank(A) < rank(A|b)       → no solution
rank(A) = rank(A|b) = n   → unique solution
rank(A) = rank(A|b) < n   → infinitely many solutions

where n is the number of unknowns.

Elementary row operations:

1. Swap two rows.
2. Multiply a row by a nonzero scalar.
3. Add a multiple of one row to another.
14. Rotations
2D rotation matrix

Counterclockwise rotation by θ:

R
θ
	​

=(
cosθ
sinθ
	​

−sinθ
cosθ
	​

)
Rotation preserves length
∣R
θ
	​

v
∣=∣
v
∣
Rotation preserves dot products
(R
θ
	​

v
)⋅(R
θ
	​

w
)=
v
⋅
w
Composition
R
θ
2
	​

	​

R
θ
1
	​

	​

=R
θ
1
	​

+θ
2
	​

	​

3D rotations

About x-axis:

R
x
	​

(θ)=
	​

1
0
0
	​

0
cosθ
sinθ
	​

0
−sinθ
cosθ
	​

	​


About y-axis:

R
y
	​

(θ)=
	​

cosθ
0
−sinθ
	​

0
1
0
	​

sinθ
0
cosθ
	​

	​


About z-axis:

R
z
	​

(θ)=
	​

cosθ
sinθ
0
	​

−sinθ
cosθ
0
	​

0
0
1
	​

	​

Matrix exponential form
R(θ)=e
θL

with generator

L=(
0
1
	​

−1
0
	​

)

Matrix exponential:

e
M
=
n=0
∑
∞
	​

n!
M
n
	​


For the 2D rotation generator:

L
2
=−I

so

e
θL
=Icosθ+Lsinθ
15. Transpose, Conjugate, Hermitian Conjugate

For a matrix A:

Transpose
(A
T
)
ij
	​

=A
ji
	​

Complex conjugate
(A
∗
)
ij
	​

=(A
ij
	​

)
∗
Hermitian conjugate
A
†
=(A
∗
)
T

or

(A
†
)
ij
	​

=(A
ji
	​

)
∗
Hermitian matrix
A
†
=A
Anti-Hermitian matrix
A
†
=−A
Symmetric matrix
A
T
=A
Antisymmetric matrix
A
T
=−A
Orthogonal matrix
Q
T
Q=I

so

Q
−1
=Q
T
Unitary matrix
U
†
U=I

so

U
−1
=U
†
Product rule
(AB)
†
=B
†
A
†
16. Trace

The trace of a square matrix is the sum of diagonal entries:

trA=A
ii
	​

=
i
∑
	​

A
ii
	​

Linearity
tr(aA+bB)=atrA+btrB
Cyclic property
tr(AB)=tr(BA)

More generally:

tr(ABC)=tr(BCA)=tr(CAB)
17. Determinants
2x2 determinant
det(
a
c
	​

b
d
	​

)=ad−bc
3x3 determinant by scalar triple product

If columns are A, B, C:

det(A B C)=
A
⋅(
B
×
C
)
Determinant of triangular matrix

For upper or lower triangular matrix:

detA=
i
∏
	​

A
ii
	​

Determinant and invertibility
detA

=0⟺A
−1
 exists

Equivalent statements for square A:

det(A) ≠ 0
columns are linearly independent
rows are linearly independent
rank(A) = n
nullity(A) = 0
A is invertible
A x = b has a unique solution for every b
Determinant and volume

The determinant gives signed volume scaling.

For a parallelepiped with edge vectors A, B, C:

V
parallelepiped
	​

=∣det(A B C)∣

For a tetrahedron:

V
tetrahedron
	​

=
6
1
	​

∣det(A B C)∣
Row operations and determinant
Swap two rows:
det changes sign.

Multiply one row by c:
det is multiplied by c.

Add a multiple of one row to another:
det is unchanged.
18. Jacobians and Coordinate Changes

For coordinate transformation

x
i
	​

=x
i
	​

(u
1
	​

,…,u
n
	​

)

Jacobian determinant:

J=det(
∂u
j
	​

∂x
i
	​

	​

)

Volume element:

dx
1
	​

dx
2
	​

⋯dx
n
	​

=∣J∣du
1
	​

du
2
	​

⋯du
n
	​

Polar coordinates
x=rcosθ
y=rsinθ

Jacobian:

J=r

Area element:

dA=rdrdθ
Spherical coordinates

Physics convention:

x=rsinθcosϕ
y=rsinθsinϕ
z=rcosθ

Jacobian:

J=r
2
sinθ

Volume element:

dV=r
2
sinθdrdθdϕ

Volume of sphere:

V=∫
0
R
	​

∫
0
π
	​

∫
0
2π
	​

r
2
sinθdϕdθdr=
3
4
	​

πR
3
19. Matrix Inverses

A square matrix inverse satisfies:

A
−1
A=AA
−1
=I
Inverse exists iff
detA

=0
Row-reduction method
(A I)→(I A
−1
)
Cofactor method
A
−1
=
detA
C
A
T
	​

	​


where C_A is the cofactor matrix.

Inverse product rule
(AB)
−1
=B
−1
A
−1
Inverse transpose rule
(A
T
)
−1
=(A
−1
)
T
Orthogonal inverse
Q
−1
=Q
T
Unitary inverse
U
−1
=U
†
20. Quadratic Forms

A quadratic form is a homogeneous degree-2 polynomial:

Q(x
1
	​

,…,x
n
	​

)=
x
T
Q
x

For two variables:

Q(x
1
	​

,x
2
	​

)=ax
1
2
	​

+2bx
1
	​

x
2
	​

+cx
2
2
	​


Matrix:

Q=(
a
b
	​

b
c
	​

)
Matrix from second derivatives
Q
ij
	​

=
2
1
	​

∂x
i
	​

∂x
j
	​

∂
2
Q
	​

Antisymmetric parts vanish

If R^T=-R, then

x
T
R
x
=0

Therefore only the symmetric part contributes:

x
T
M
x
=
x
T
(
2
M+M
T
	​

)
x

Symmetric part:

M
S
	​

=
2
M+M
T
	​


Antisymmetric part:

M
A
	​

=
2
M−M
T
	​

21. Eigenvalues and Eigenvectors

Eigenvalue equation:

M
v
=λ
v

or

(M−λI)
v
=0

Nontrivial solutions exist when:

det(M−λI)=0

This is the characteristic equation.

Eigenspace
E
λ
	​

=ker(M−λI)
Diagonal matrices

If

D=diag(d
1
	​

,…,d
n
	​

)

then eigenvalues are:

d
1
	​

,…,d
n
	​

Triangular matrices

Eigenvalues of triangular matrices are the diagonal entries.

Hermitian matrices

If

H
†
=H

then:

eigenvalues are real
eigenvectors belonging to distinct eigenvalues are orthogonal
Real symmetric matrices

If

A
T
=A

then:

eigenvalues are real
there is an orthonormal eigenbasis
Unitary matrices

If

U
†
U=I

then eigenvalues lie on the unit circle:

∣λ∣=1
Anti-Hermitian matrices

If

A
†
=−A

then eigenvalues are purely imaginary.

Spectral decomposition

For an orthonormal eigenbasis:

M=
i
∑
	​

λ
i
	​

e
^
i
	​

e
^
i
†
	​


Resolution of identity:

I=
i
∑
	​

e
^
i
	​

e
^
i
†
	​

22. CO2 Normal Modes

Model:

O — C — O

Displacements:

x
=
	​

x
1
	​

x
2
	​

x
3
	​

	​

	​


Potential energy:

U=
2
1
	​

k(x
2
	​

−x
1
	​

)
2
+
2
1
	​

k(x
3
	​

−x
2
	​

)
2

Matrix form:

U=
2
1
	​

x
T
K
x

with

K=
	​

k
−k
0
	​

−k
2k
−k
	​

0
−k
k
	​

	​


Eigenvalues:

λ
1
	​

=0
λ
2
	​

=k
λ
3
	​

=3k

Normalized eigenvectors:

s
^
1
	​

=
3
	​

1
	​

	​

1
1
1
	​

	​

s
^
2
	​

=
2
	​

1
	​

	​

1
0
−1
	​

	​

s
^
3
	​

=
6
	​

1
	​

	​

1
−2
1
	​

	​


Interpretation:

s1: translation mode
s2: antisymmetric stretch
s3: symmetric stretch

Mass matrix:

M=
	​

m
o
	​

0
0
	​

0
m
c
	​

0
	​

0
0
m
o
	​

	​

	​


Equation of motion:

M
x
¨
=−K
x

so

x
¨
=−A
x

where

A=M
−1
K

Frequencies come from eigenvalues of A:

ω
i
2
	​

=λ
i
	​

(A)
23. Diagonalization and Change of Basis

A matrix is diagonalizable if there exists invertible S such that:

D=S
−1
MS

Then:

M=SDS
−1

If columns of S are eigenvectors of M, then D contains eigenvalues.

Vector coordinate transformation

If basis changes from e to f, with basis matrix C, then:

[
v
]
e
	​

=C[
v
]
f
	​


so

[
v
]
f
	​

=C
−1
[
v
]
e
	​

Matrix transformation
[M]
f
	​

=C
−1
[M]
e
	​

C
Similarity transformation
M
~
=S
−1
MS

Similar matrices have the same:

trace
determinant
eigenvalues
rank
nullity
characteristic polynomial
Matrix functions through diagonalization

If

M=SDS
−1

then

f(M)=Sf(D)S
−1

For diagonal D:

f(D)=diag(f(d
1
	​

),…,f(d
n
	​

))
Matrix exponential through diagonalization
e
M
=Se
D
S
−1

where

e
D
=diag(e
d
1
	​

,…,e
d
n
	​

)
Trace-exponential identity

For diagonalizable M:

det(e
M
)=e
trM
24. Simultaneous Diagonalization

If two diagonalizable matrices commute:

AB=BA

then under appropriate conditions they can be simultaneously diagonalized.

Important result:

If

A
v
=λ
v

and

AB=BA

then

A(B
v
)=λ(B
v
)

So Bv lies in the same eigenspace of A.

If the eigenspace is one-dimensional, then v is also an eigenvector of B.

25. Tensors

A type (p,q) tensor eats:

p dual vectors
q vectors

and returns a scalar, linearly in every slot.

Components:

T
j
1
	​

⋯j
q
	​

i
1
	​

⋯i
p
	​

	​


Rank:

p+q
Examples

Scalar:

type (0,0)

Vector:

type (1,0)

Dual vector:

type (0,1)

Linear map:

type (1,1)

Metric:

type (0,2)
Tensor product

If

A has type (p,q)

and

B has type (r,s)

then

A⊗B

has type

(p+r,q+s)

Components multiply:

(A⊗B)
j
1
	​

⋯j
q
	​

b
1
	​

⋯b
s
	​

i
1
	​

⋯i
p
	​

a
1
	​

⋯a
r
	​

	​

=A
j
1
	​

⋯j
q
	​

i
1
	​

⋯i
p
	​

	​

B
b
1
	​

⋯b
s
	​

a
1
	​

⋯a
r
	​

	​

Contraction

Contraction sums one upper and one lower index.

Example:

T
 i
i
	​


For a matrix, contraction gives trace:

M
 i
i
	​

=trM
Kronecker delta tensor
δ
j
i
	​


acts as identity:

δ
j
i
	​

v
j
=v
i
Levi-Civita tensor

In 3D:

ϵ
ijk
	​


encodes oriented volume and cross products.

26. Tensor Transformation Laws

Suppose basis changes by

f
^
	​

j
	​

=C
 j
i
	​

e
^
i
	​


Then components of a type (p,q) tensor transform as:

T
[f]j
1
	​

⋯j
q
	​

i
1
	​

⋯i
p
	​

	​

=(C
−1
)
 k
1
	​

i
1
	​

	​

⋯(C
−1
)
 k
p
	​

i
p
	​

	​

T
[e]ℓ
1
	​

⋯ℓ
q
	​

k
1
	​

⋯k
p
	​

	​

C
 j
1
	​

ℓ
1
	​

	​

⋯C
 j
q
	​

ℓ
q
	​

	​


Upper indices transform with C^{-1}.

Lower indices transform with C.

Vector components
v
[f]
i
	​

=(C
−1
)
 j
i
	​

v
[e]
j
	​

Dual vector components
α
[f]i
	​

=α
[e]j
	​

C
 i
j
	​

Linear transformation
M
[f]
	​

=C
−1
M
[e]
	​

C
Type (0,2) tensor in matrix form
F
[f]
mat
	​

=C
T
F
[e]
mat
	​

C

For orthogonal C, since C^T=C^{-1}, this resembles a similarity transformation.

27. Metric Tensor

The metric measures lengths and inner products.

In components:

v
⋅
w
=g
ij
	​

v
i
w
j
Lowering an index

Given vector components v^j, the dual vector components are:

v
i
	​

=g
ij
	​

v
j
Raising an index
v
i
=g
ij
v
j
	​


where

g
ij

is the inverse metric:

g
ik
g
kj
	​

=δ
j
i
	​

Cartesian metric
g
ij
	​

=δ
ij
	​

Spherical coordinate metric

For coordinates (r,θ,φ):

g=
	​

1
0
0
	​

0
r
2
0
	​

0
0
r
2
sin
2
θ
	​

	​


Line element:

ds
2
=dr
2
+r
2
dθ
2
+r
2
sin
2
θdϕ
2

Volume element:

dV=
detg
	​

drdθdϕ=r
2
sinθdrdθdϕ
28. Stress, Strain, and Stiffness
Stress tensor

Stress is a type (0,2) tensor.

Component interpretation:

σ
ij
	​


means:

j-component of force per area
on face whose normal is in i-direction

For static equilibrium without internal torque:

σ
ij
	​

=σ
ji
	​

Principal stresses

Raise an index using the metric to form a linear map:

σ
~
 j
i
	​

=g
ik
σ
kj
	​


Eigenvalue problem:

σ
~
v
=λ
v

Eigenvalues are principal stresses.

Eigenvectors give principal directions.

Strain tensor

Strain is also type (0,2) and symmetric:

ϵ
ij
	​

=ϵ
ji
	​


Normal strain:

ϵ
11
	​

=
x
0
	​

Δx
	​


Shear strain example:

ϵ
12
	​

Hooke's law in tensor form
σ
ij
	​

=C
ij
  kl
	​

ϵ
kl
	​


Stiffness tensor type:

(2,2)

or with all lowered indices:

C
ijkl
	​

Symmetries
C
ijkl
	​

=C
jikl
	​

C
ijkl
	​

=C
ijlk
	​


Additional symmetry in Voigt form:

C
ijkl
	​

=C
klij
	​

Number of components

General type (2,2) tensor in 3D:

3
4
=81

With stress/strain symmetries:

6×6=36

With Voigt symmetry:

2
6(6+1)
	​

=21

Isotropic material:

only 2 independent constants
Isotropic stiffness tensor
C
  kℓ
ij
	​

=(K−
3
2
	​

μ)g
ij
g
kℓ
	​

+μ(δ
k
i
	​

δ
ℓ
j
	​

+δ
ℓ
i
	​

δ
k
j
	​

)

where:

K = bulk modulus
μ = shear modulus
29. First-Order ODEs
Separable ODE
dt
dy
	​

=f(t)g(y)

Separate:

g(y)
dy
	​

=f(t)dt

Integrate both sides.

First-order linear ODE

Standard form:

y
˙
	​

+p(t)y=q(t)

Integrating factor:

μ(t)=e
∫p(t)dt

Solution with initial condition y(0)=y_0:

I(t)=∫
0
t
	​

p(t
′
)dt
′
y(t)=e
−I(t)
∫
0
t
	​

q(t
′
)e
I(t
′
)
dt
′
+y
0
	​

e
−I(t)
Linear drag

Equation:

m
v
˙
=−γv

Solution:

v(t)=v
0
	​

e
−γt/m

Position:

x(t)−x(0)=∫
0
t
	​

v(t
′
)dt
′
=
γ
mv
0
	​

	​

(1−e
−γt/m
)

Total distance:

D
∞
	​

=
γ
mv
0
	​

	​

30. Coupled First-Order ODE Systems

System:

dt
d
y
	​

	​

=P
y
	​


If

P
v
i
	​

=λ
i
	​

v
i
	​


then

y
	​

i
	​

(t)=e
λ
i
	​

t
v
i
	​


is a solution.

General solution:

y
	​

(t)=
i
∑
	​

c
i
	​

e
λ
i
	​

t
v
i
	​


Use initial condition:

y
	​

(0)=
i
∑
	​

c
i
	​

v
i
	​


to solve for coefficients.

31. Higher-Order Linear ODEs
Constant-coefficient homogeneous ODE

Example:

a
n
	​

y
(n)
+a
n−1
	​

y
(n−1)
+⋯+a
1
	​

y
˙
	​

+a
0
	​

y=0

Use ansatz:

y=e
λt

Characteristic polynomial:

a
n
	​

λ
n
+a
n−1
	​

λ
n−1
+⋯+a
1
	​

λ+a
0
	​

=0
Distinct real roots

If roots are λ_i:

y(t)=
i
∑
	​

C
i
	​

e
λ
i
	​

t
Complex roots

If

λ=α±iβ

then real solutions:

e
αt
cosβt
e
αt
sinβt
Repeated roots

If root λ has multiplicity m, solutions:

e
λt
,te
λt
,t
2
e
λt
,…,t
m−1
e
λt
32. Driven Oscillator and Resonance

Equation:

m
y
¨
	​

+2mγ
y
˙
	​

+mω
0
2
	​

y=F
0
	​

e
iωt

Divide by m:

y
¨
	​

+2γ
y
˙
	​

+ω
0
2
	​

y=
m
F
0
	​

	​

e
iωt

Trial particular solution:

y
p
	​

(t)=C(ω)e
iωt

Substitute:

C(ω)=
ω
0
2
	​

−ω
2
+2iγω
F
0
	​

/m
	​


Amplitude:

∣C(ω)∣=
(ω
0
2
	​

−ω
2
)
2
+4γ
2
ω
2
	​

F
0
	​

/m
	​


Resonance frequency for underdamped oscillator:

ω
res
	​

=
ω
0
2
	​

−2γ
2
	​


valid when:

ω
0
2
	​

>2γ
2
33. Wronskian

For functions f_1,...,f_n:

W(f
1
	​

,…,f
n
	​

)=det
	​

f
1
	​

f
1
′
	​

⋮
f
1
(n−1)
	​

	​

f
2
	​

f
2
′
	​

⋮
f
2
(n−1)
	​

	​

⋯
⋯
⋱
⋯
	​

f
n
	​

f
n
′
	​

⋮
f
n
(n−1)
	​

	​

	​


If

W

=0

on an interval, the functions are linearly independent.

For exponentials:

f
i
	​

(t)=e
λ
i
	​

t

with distinct λ_i, the Wronskian is nonzero.

34. Euler-Cauchy Equations

Form:

a
n
	​

t
n
y
(n)
+a
n−1
	​

t
n−1
y
(n−1)
+⋯+a
1
	​

t
y
˙
	​

+a
0
	​

y=r(t)

Useful substitution:

t=e
z

Then:

dt
d
	​

=e
−z
dz
d
	​


and

t
2
dt
2
d
2
y
	​

=
dz
2
d
2
y
	​

−
dz
dy
	​


Power-law ansatz also works:

y=t
r
35. Bernoulli Equations

Form:

y
˙
	​

+p(t)y=q(t)y
n

Substitution:

u=y
1−n

Then Bernoulli equation becomes first-order linear in u.

36. Exact Differential Equations

Form:

M(y,t)dy+N(y,t)dt=0

or

M(y,t)
y
˙
	​

+N(y,t)=0

Exact if:

∂t
∂M
	​

=
∂y
∂N
	​


Then there exists potential function u(y,t) such that:

∂y
∂u
	​

=M
∂t
∂u
	​

=N

Solution:

u(y,t)=C
37. Legendre Polynomials and Frobenius Method
Legendre differential equation
(1−x
2
)y
′′
−2xy
′
+ℓ(ℓ+1)y=0

Solutions include Legendre polynomials:

P
ℓ
	​

(x)

First few:

P
0
	​

(x)=1
P
1
	​

(x)=x
P
2
	​

(x)=
2
1
	​

(3x
2
−1)
P
3
	​

(x)=
2
1
	​

(5x
3
−3x)
P
4
	​

(x)=
8
1
	​

(35x
4
−30x
2
+3)
Frobenius ansatz
y(x)=x
r
m=0
∑
∞
	​

a
m
	​

x
m
=
m=0
∑
∞
	​

a
m
	​

x
m+r

with

a
0
	​


=0

Steps:

1. Substitute the series into the ODE.
2. Find the lowest power.
3. Set coefficient of lowest power to zero.
4. This gives the indicial equation.
5. Solve for r.
6. Derive recursion relation for coefficients.

For Legendre equation, the indicial roots near x=0 are:

r=0

and

r=1
38. Fourier Sine Series on a String

For functions on [0,L] satisfying:

f(0)=f(L)=0

basis functions:

f
^
	​

n
	​

(x)=
L
2
	​

	​

sin(
L
nπx
	​

),n=1,2,3,…

Orthonormality:

∫
0
L
	​

f
^
	​

n
	​

(x)
f
^
	​

m
	​

(x)dx=δ
nm
	​


Expansion:

g(x)=
n=1
∑
∞
	​

c
n
	​

f
^
	​

n
	​

(x)

Coefficients:

c
n
	​

=∫
0
L
	​

f
^
	​

n
	​

(x)g(x)dx

Energy fraction in harmonic n:

E
total
	​

E
n
	​

	​

=
∥
g
	​

∥
2
∣c
n
	​

∣
2
	​

39. Trigonometric Fourier Series

For functions with period 2π:

f(θ)=
2
a
0
	​

	​

+
n=1
∑
∞
	​

a
n
	​

cos(nθ)+
n=1
∑
∞
	​

b
n
	​

sin(nθ)

Inner product:

f
	​

⋅
g
	​

=
π
1
	​

∫
−π
π
	​

f
∗
(θ)g(θ)dθ

Coefficients:

a
0
	​

=
π
1
	​

∫
−π
π
	​

f(θ)dθ
a
n
	​

=
π
1
	​

∫
−π
π
	​

f(θ)cos(nθ)dθ
b
n
	​

=
π
1
	​

∫
−π
π
	​

f(θ)sin(nθ)dθ
Parity rules

If f is even:

f(−θ)=f(θ)

then:

b
n
	​

=0

If f is odd:

f(−θ)=−f(θ)

then:

a
0
	​

=0,a
n
	​

=0
Square wave

For the odd square wave:

f(θ)={
1,
−1,
	​

0<θ<π
−π<θ<0
	​


Fourier series:

f(θ)=
π
4
	​

[sinθ+
3
1
	​

sin3θ+
5
1
	​

sin5θ+⋯]

or

f(θ)=
π
4
	​

n=1
n odd
	​

∑
∞
	​

n
sin(nθ)
	​

Differentiation rule

If

f(θ)=
2
a
0
	​

	​

+
n=1
∑
∞
	​

a
n
	​

cos(nθ)+
n=1
∑
∞
	​

b
n
	​

sin(nθ)

then

f
′
(θ)=
n=1
∑
∞
	​

nb
n
	​

cos(nθ)−
n=1
∑
∞
	​

na
n
	​

sin(nθ)

So derivative coefficients:

a
~
n
	​

=nb
n
	​

b
~
n
	​

=−na
n
	​

40. Exponential Fourier Series

For period:

L=
k
0
	​

2π
	​


basis:

e
^
n
	​

(x)=e
ink
0
	​

x
,n∈Z

Expansion:

f(x)=
n=−∞
∑
∞
	​

c
n
	​

e
ink
0
	​

x

Coefficients:

c
n
	​

=
L
1
	​

∫
x
0
	​

x
0
	​

+L
	​

e
−ink
0
	​

x
f(x)dx

Orthonormality:

L
1
	​

∫
x
0
	​

x
0
	​

+L
	​

e
−ink
0
	​

x
e
imk
0
	​

x
dx=δ
nm
	​

Reality condition

If f(x) is real:

c
−n
	​

=c
n
∗
	​

Parity conditions

If f is even:

c
−n
	​

=c
n
	​


If f is odd:

c
−n
	​

=−c
n
	​

Derivative rule

If

f(x)=
n
∑
	​

c
n
	​

e
ink
0
	​

x

then

f
′
(x)=
n
∑
	​

(ink
0
	​

)c
n
	​

e
ink
0
	​

x

So:

c
~
n
	​

=ink
0
	​

c
n
	​

41. Fourier Transform

Convention used in this course:

Inverse transform
f(x)=
2π
1
	​

∫
−∞
∞
	​

c(k)e
ikx
dk
Transform
c(k)=∫
−∞
∞
	​

e
−ikx
f(x)dx

Also written:

c(k)=F[f](k)
f(x)=F
−1
[c](x)
Derivative rule
F[f
′
(x)](k)=ikF[f](k)
F[f
′′
(x)](k)=−k
2
F[f](k)
Shift rule

If

g(x)=f(x−x
0
	​

)

then

G(k)=e
−ikx
0
	​

F(k)
Modulation rule

If

g(x)=e
ik
0
	​

x
f(x)

then

G(k)=F(k−k
0
	​

)
42. Dirac Delta, Heaviside, and Ramp
Dirac delta

Sifting property:

∫
−∞
∞
	​

f(x)δ(x−x
0
	​

)dx=f(x
0
	​

)

Finite interval version:

∫
a
b
	​

f(x)δ(x−x
0
	​

)dx={
f(x
0
	​

),
0,
	​

a<x
0
	​

<b
otherwise
	​

Fourier representation
∫
−∞
∞
	​

e
iax
dx=2πδ(a)
Delta scaling
δ(a(x−x
0
	​

))=
∣a∣
1
	​

δ(x−x
0
	​

)
Multiple roots

If g(x) has simple roots x_i, then:

δ(g(x))=
i
∑
	​

∣g
′
(x
i
	​

)∣
δ(x−x
i
	​

)
	​


Example:

δ((x−x
1
	​

)(x−x
2
	​

))=
∣x
1
	​

−x
2
	​

∣
δ(x−x
1
	​

)+δ(x−x
2
	​

)
	​

Heaviside step function
Θ(x)={
1,
0,
	​

x≥0
x<0
	​


Derivative:

dx
dΘ
	​

=δ(x)

Integral:

Θ(x)=∫
−∞
x
	​

δ(x
′
)dx
′
Ramp function
R(x)=xΘ(x)

Derivative:

dx
dR
	​

=Θ(x)

Integral:

R(x)=∫
−∞
x
	​

Θ(x
′
)dx
′
43. Fourier Transform Examples
Delta function
F[δ(x−x
0
	​

)](k)=e
−ikx
0
	​

Plane wave
F[e
ik
0
	​

x
](k)=2πδ(k−k
0
	​

)
Sine
sin(k
0
	​

x)=
2i
e
ik
0
	​

x
−e
−ik
0
	​

x
	​


Therefore:

F[sin(k
0
	​

x)](k)=
i
π
	​

[δ(k−k
0
	​

)−δ(k+k
0
	​

)]
Cosine
cos(k
0
	​

x)=
2
e
ik
0
	​

x
+e
−ik
0
	​

x
	​

F[cos(k
0
	​

x)](k)=π[δ(k−k
0
	​

)+δ(k+k
0
	​

)]
Gaussian

For normalized Gaussian:

f(t)=
2πσ
2
	​

1
	​

e
−t
2
/(2σ
2
)

Fourier transform:

F(ω)=e
−σ
2
ω
2
/2

Time width and frequency width are inversely related.

44. Convolution

Definition:

(f∗g)(t)=∫
−∞
∞
	​

f(s)g(t−s)ds

Equivalent:

(f∗g)(t)=∫
−∞
∞
	​

f(t−s)g(s)ds
Convolution theorem

Fourier transform of convolution:

F[f∗g]=F(ω)G(ω)

Fourier transform of product:

F[fg]=
2π
1
	​

(F∗G)
Heaviside convolution
(Θ∗Θ)(t)=R(t)=tΘ(t)
45. Wave Equation on a String

PDE:

∂t
2
∂
2
f
	​

=
ρ
T
	​

∂x
2
∂
2
f
	​


Wave speed:

v=
ρ
T
	​

	​


Boundary conditions:

f(0,t)=0
f(L,t)=0

Standing wave eigenfunctions:

e
n
	​

(x)=
L
2
	​

	​

sin(
L
nπx
	​

)

Eigenvalues of spatial operator:

λ
n
	​

=−
ρ
T
	​

(
L
nπ
	​

)
2

Frequencies:

ω
n
	​

=
∣λ
n
	​

∣
	​

=
L
nπ
	​

ρ
T
	​

	​


General solution released from rest:

f(x,t)=
n=1
∑
∞
	​

c
n
	​

cos(ω
n
	​

t)e
n
	​

(x)
46. Diffusion Equation

Equation:

∂t
∂ρ
	​

=α
∂x
2
∂
2
ρ
	​


Fourier transform in space:

R(k,t)=F[ρ(x,t)]

Derivative rule:

F[
∂x
2
∂
2
ρ
	​

]=−k
2
R(k,t)

Transformed PDE:

∂t
∂R
	​

=−αk
2
R

Solution:

R(k,t)=e
−αk
2
t
R
0
	​

(k)
Gaussian initial condition
ρ
0
	​

(x)=
2πσ
2
	​

1
	​

e
−x
2
/(2σ
2
)

Transform:

R
0
	​

(k)=e
−σ
2
k
2
/2

At time t:

R(k,t)=e
−(σ
2
/2+αt)k
2

Solution remains Gaussian:

ρ(x,t)=
2π(σ
2
+2αt)
	​

1
	​

exp[−
2(σ
2
+2αt)
x
2
	​

]

Width:

σ(t)=
σ
2
+2αt
	​

Diffusion Green's function

Point-source initial condition:

ρ
0
	​

(x)=δ(x−x
0
	​

)

Solution:

G(x,x
0
	​

,t)=
4παt
	​

1
	​

exp[−
4αt
(x−x
0
	​

)
2
	​

]

General solution through convolution:

ρ(x,t)=∫
−∞
∞
	​

G(x,x
0
	​

,t)ρ
0
	​

(x
0
	​

)dx
0
	​

47. Separation of Variables

General method:

1. Assume product solution.
2. Substitute into PDE.
3. Divide by product.
4. Separate variables.
5. Set each side equal to a constant.
6. Solve resulting ODEs.
7. Apply boundary conditions.
8. Superpose modes.
9. Use initial conditions to find coefficients.
48. Square Drumhead Wave Equation

PDE:

∂t
2
∂
2
u
	​

=v
2
(
∂x
2
∂
2
u
	​

+
∂y
2
∂
2
u
	​

)

Domain:

0≤x≤L,0≤y≤L

Boundary conditions:

u(0,y,t)=0
u(L,y,t)=0
u(x,0,t)=0
u(x,L,t)=0

Separated solution:

u(x,y,t)=X(x)Y(y)T(t)

Spatial eigenfunctions:

X
n
	​

(x)=sin(
L
nπx
	​

)
Y
m
	​

(y)=sin(
L
mπy
	​

)

Mode shape:

S
nm
	​

(x,y)=sin(
L
nπx
	​

)sin(
L
mπy
	​

)

Frequency:

ω
nm
	​

=
L
πv
	​

n
2
+m
2
	​


Mode solution released from rest:

u
nm
	​

(x,y,t)=sin(
L
nπx
	​

)sin(
L
mπy
	​

)cos(ω
nm
	​

t)

General solution:

u(x,y,t)=
n=1
∑
∞
	​

m=1
∑
∞
	​

b
nm
	​

sin(
L
nπx
	​

)sin(
L
mπy
	​

)cos(ω
nm
	​

t)

Coefficients from initial shape u_0(x,y):

b
nm
	​

=(
L
2
	​

)
2
∫
0
L
	​

∫
0
L
	​

u
0
	​

(x,y)sin(
L
nπx
	​

)sin(
L
mπy
	​

)dxdy

For point displacement:

u
0
	​

(x,y)=δ(x−L/2)δ(y−L/2)

coefficients:

b
nm
	​

=(
L
2
	​

)
2
sin(
2
nπ
	​

)sin(
2
mπ
	​

)

Only odd n,m contribute.

49. Laplace Equation in Spherical Coordinates

Laplace equation:

∇
2
T=0

Spherical Laplacian:

∇
2
f=
r
2
1
	​

∂r
∂
	​

(r
2
∂r
∂f
	​

)+
r
2
sinθ
1
	​

∂θ
∂
	​

(sinθ
∂θ
∂f
	​

)+
r
2
sin
2
θ
1
	​

∂ϕ
2
∂
2
f
	​


Separation ansatz:

T(r,θ,ϕ)=R(r)Y(θ,ϕ)

Radial equation:

r
2
R
′′
+2rR
′
−ℓ(ℓ+1)R=0

Solutions:

R(r)=Ar
ℓ
+Br
−(ℓ+1)

Inside a sphere, finite at r=0 requires:

B=0

so:

R(r)=Ar
ℓ

Angular equation defines spherical harmonics:

Y
ℓ
m
	​

(θ,ϕ)

Azimuthal equation:

dϕ
2
d
2
Φ
	​

=−m
2
Φ

Periodicity:

Φ(ϕ+2π)=Φ(ϕ)

requires:

m∈Z
50. Core Problem Templates
Template A — Small-parameter expansion
1. Write the exact expression.
2. Identify ε ≪ 1.
3. Rewrite in terms of ε.
4. Taylor expand.
5. Keep the lowest nonzero term.
6. Check dimensions and physical scaling.
Template B — Complex-number manipulation
1. Convert to polar form.
2. Use multiplication as rotation/scaling.
3. Use Euler's formula.
4. For roots, add 2πk to phase.
5. Convert back to Cartesian if needed.
Template C — Prove something is linear
Take arbitrary a,b and vectors v,w.
Compute T(av+bw).
Show it equals aT(v)+bT(w).
Template D — Prove subspace
1. Check zero vector.
2. Check closure under arbitrary linear combination.
Template E — Inner-product coefficient extraction
Given f = Σ c_n e_n.
Take inner product with e_m.
Use e_m · e_n = δ_mn.
Conclude c_m = e_m · f.
Template F — Projection
Build orthonormal basis of allowed subspace.
Project vector using Σ(e_i · v)e_i.
Interpret projected vector physically.
Template G — Matrix system
Convert equations to A x = b.
Build augmented matrix.
Row-reduce.
Compare rank(A) and rank(A|b).
Classify solution.
Template H — Image/kernel
Image: compute Mv or span columns.
Kernel: solve Mv = 0.
Use rank-nullity.
Template I — Determinant geometry
Put vectors as matrix columns.
Compute determinant.
Magnitude gives volume scaling.
Zero determinant means linear dependence.
Template J — Eigenmode problem
1. Build operator/matrix.
2. Solve det(M - λI)=0.
3. Find eigenvectors.
4. Normalize if appropriate.
5. Interpret modes physically.
6. Expand initial condition in eigenbasis.
Template K — Diagonalization
1. Find eigenvectors.
2. Put eigenvectors into S as columns.
3. Compute D = S^{-1}MS.
4. Solve in diagonal basis.
5. Transform back.
Template L — Tensor transformation
1. Identify tensor type.
2. Apply C^{-1} to each upper index.
3. Apply C to each lower index.
4. Contract repeated upper/lower pairs.
Template M — ODE classification
Identify type:
- separable
- first-order linear
- exact
- Bernoulli
- constant-coefficient
- Euler-Cauchy
- coupled linear system

Apply matching method.
Use initial conditions.
Check solution.
Template N — Fourier/PDE solving
1. Transform or expand in eigenmodes.
2. Replace derivatives by algebraic factors.
3. Solve resulting ODE/algebraic equation.
4. Inverse transform or reconstruct sum.
5. Interpret physically.
Template O — Green's function
1. Solve response to point source.
2. Interpret response as G(x,x0,t).
3. Convolve G with initial/source distribution.
51. Big Conceptual Map
Taylor expansion:
local approximation

Complex numbers:
rotation + oscillation + decay

Vector spaces:
objects you can add and scale

Dual vectors:
linear measurement machines

Inner products:
geometry, projection, components

Matrices:
linear machines

Determinants:
volume scaling and invertibility

Eigenvectors:
directions where machines act simply

Diagonalization:
basis where coupled systems decouple

Tensors:
basis-independent multilinear geometry

Metric:
machine for measuring lengths and lowering indices

ODEs:
finite-dimensional dynamics

Fourier series:
basis expansion for periodic functions

Fourier transform:
continuous basis expansion into waves

Dirac delta:
idealized point source and identity kernel

Convolution:
weighted superposition of shifted responses

PDEs:
infinite-dimensional dynamics

Green's functions:
response to a point source

Separation of variables:
turn PDEs into eigenvalue problems

Final thesis:

Mathematical physics is the art of choosing the representation
where the structure of the problem becomes obvious.