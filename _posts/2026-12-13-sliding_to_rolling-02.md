---
title: Sliding to rolling with SymPy: Part 2 cylinder
date: 2026-12-13
layout: post
published: True
---

## Sliding to rolling with SymPy:
## Part 2 cylinder

I have built a sympy model to derive the equations of the motion of a symetric bowling ball sliding down the bowling lane.

In order to better understand Sympy, In part 1, I first used it to model a sliding block which, due to the friction, just slows down to a stop.

Here, in part 2, I add rotation in one plane to model a sliding cylinder.

In part 3, I will add another dimension to model a sliding sphere.

**Method (identical in all three models)**

1. Write the friction law and Newton's laws (force and torque) as equations.
2. Solve the equations for the accelerations.
3. Integrate to get velocity, spin and position as functions of time.
4. Solve "contact point at rest relative to the surface" for the time sliding ends, `t_stop`.
5. Substitute `t_stop` into position and velocity to get the state at the end of sliding.

**Meaning of "stop".** The block really stops. The cylinder and sphere stop *sliding* and start *rolling*: `t_stop` is the instant the contact point comes to rest relative to the surface, although the body keeps moving.

**Conventions**

- x is horizontal, z is up. Spin components are positive by the right-hand rule about each axis.
- A body rolling in the +x direction has positive spin about y, with v = Rω.
- Friction opposes the velocity of the contact point relative to the surface, called the *slip velocity* u. The friction force has constant magnitude μN with N = mg, because the surface is horizontal and there is no vertical motion.
- Moment of inertia: I = m k², with k the radius of gyration. The shape enters only through k.

| Shape | k² / R² |
|---|---|
| Solid cylinder | 1/2 |
| Hollow cylinder | 1 |


## Setup

The `show(label, expr)` function just prints an expression as an equation. The symbols `t`, `m`, `g`, `mu`, `R` and `k` are declared `positive=True`, which lets SymPy simplify square roots and signs without extra assumptions. `s` is a dummy variable used inside integrals, so that `t` only appears as an upper limit.


```python
import sympy as sp
from IPython.display import display, Math

def show(label, expr):
    display(Math(label + ' = ' + sp.latex(expr)))

t = sp.symbols('t')                                  # time
s = sp.symbols('s')                                  # dummy integration variable
m, g, mu = sp.symbols('m g mu', positive=True)       # mass, gravity, friction coefficient
R, k = sp.symbols('R k', positive=True)              # radius, radius of gyration
```

---
# Model 2: sliding cylinder

A cylinder on a horizontal surface adds **rotation**. There are now two unknowns: the centre velocity v and the spin ω (about the cylinder axis, positive when rolling in +x).

**Slip velocity of the contact point.** The bottom point moves with the centre velocity v, plus the velocity due to spin. A cylinder spinning with positive ω carries its bottom point in the −x direction at speed Rω, so

u = v − Rω.

Rolling without slipping occurs when u = 0, i.e. v = Rω. The block was a special case of no rotation.

**Assumption:** u₀ = v₀ − Rω₀ > 0. The surface drags the contact point backwards relative to the ground, so friction points in −x and is constant until u reaches zero. u cannot change sign without passing through zero, which is why sliding ends there.

## 2a. Equations of motion

There are now four equations:

- **Friction law** (u > 0): F = −μmg.
- **Newton, translation:** F = m a.
- **Torque from friction:** the force acts at the contact point, a distance R below the axis, so τ = −R F. 
- **Newton, rotation:** τ = I α = m k² α.

Solving gives constant a and α.


```python
v0, omega0, x0 = sp.symbols('v0 omega0 x0', real=True)
F, tau, a, alpha = sp.symbols('F tau a alpha')

eq_friction = sp.Eq(F, -mu*m*g)
eq_force    = sp.Eq(F, m*a)
eq_arm      = sp.Eq(tau, -R*F)
eq_torque   = sp.Eq(tau, m*k**2*alpha)

#F_sol     = sp.solve(eq_friction, F)[0]
#a_sol     = sp.solve(eq_force.subs(F, F_sol), a)[0]
#tau_sol   = sp.solve(eq_arm.subs(F, F_sol), tau)[0]
#alpha_sol = sp.solve(eq_torque.subs(tau, tau_sol), alpha)[0]

#show('a', a_sol)
#show(r'\tau', tau_sol)
#show(r'\alpha', alpha_sol)
```


```python
# We have four equations
equations=[eq_friction,
           eq_force,    
           eq_arm,      
           eq_torque]  

# with four unknowns
unknowns=[F, a, tau, alpha]

# Solve equations for unknowns
# ( create a dictonary and take first element)
sol = sp.solve(equations, unknowns, dict=True)[0]

# Show the results
for sym, val in sol.items():
    show(sp.latex(sym), val)

    
F_sol     = sp.solve(eq_friction, F)[0]
a_sol     = sp.solve(eq_force.subs(F, F_sol), a)[0]
tau_sol   = sp.solve(eq_arm.subs(F, F_sol), tau)[0]
alpha_sol = sp.solve(eq_torque.subs(tau, tau_sol), alpha)[0]

show('a', a_sol)
show(r'\tau', tau_sol)
show(r'\alpha', alpha_sol)    
```


$\displaystyle F = - g m \mu$



$\displaystyle a = - g \mu$



$\displaystyle \alpha = \frac{R g \mu}{k^{2}}$



$\displaystyle \tau = R g m \mu$



$\displaystyle a = - g \mu$



$\displaystyle \tau = R g m \mu$



$\displaystyle \alpha = \frac{R g \mu}{k^{2}}$


## 2b. Velocity, spin and position

Same integration pattern as the block. The spin integral is new: ω(t) = ω₀ + ∫α dt.


```python
v_t     = v0     + sp.integrate(a_sol,     (s, 0, t))
omega_t = omega0 + sp.integrate(alpha_sol, (s, 0, t))
x_t     = x0     + sp.integrate(v_t.subs(t, s), (s, 0, t))

show('v(t)', v_t)
show(r'\omega(t)', omega_t)
show('x(t)', x_t)
```


$\displaystyle v(t) = - g \mu t + v_{0}$



$\displaystyle \omega(t) = \frac{R g \mu t}{k^{2}} + \omega_{0}$



$\displaystyle x(t) = - \frac{g \mu t^{2}}{2} + t v_{0} + x_{0}$


## 2c. End of sliding

The slip velocity as a function of time is u(t) = v(t) − Rω(t). Solving u(t) = 0 gives the time sliding ends:

t_stop = (v₀ − Rω₀) / (μg (1 + R²/k²))

The factor (1 + R²/k²) is the effect of rotation: friction slows the translation and speeds up the spin, so the two meet sooner than the block's v₀/(μg). Letting k → ∞ (a spin that never changes) makes the factor 1 and recovers the block.

At `t_stop` the body is rolling, which is verified by v − Rω = 0.


```python
# Calculate contact point slip velocity
u_t = v_t - R*omega_t
show('u(t)', sp.simplify(u_t))

# Solve for t when slip velocity zero
t_stop_cyl     = sp.simplify(sp.solve(sp.Eq(u_t, 0), t)[0])

# Substitute t_stop to find x, v and omega
x_stop_cyl     = x0 + sp.factor(sp.simplify(x_t.subs(t, t_stop_cyl) - x0))
v_stop_cyl     = sp.simplify(v_t.subs(t, t_stop_cyl))
omega_stop_cyl = sp.simplify(omega_t.subs(t, t_stop_cyl))

show('t_{stop}', t_stop_cyl)
show('x_{stop}', x_stop_cyl)

# Show contact point velocity at t_stop is zero
show('v_{stop}', v_stop_cyl)
show(r'\omega_{stop}', omega_stop_cyl)
show(r'v_{stop} - R\omega_{stop}', sp.simplify(v_stop_cyl - R*omega_stop_cyl))
```


$\displaystyle u(t) = - \frac{R^{2} g \mu t}{k^{2}} - R \omega_{0} - g \mu t + v_{0}$



$\displaystyle t_{stop} = \frac{k^{2} \left(- R \omega_{0} + v_{0}\right)}{g \mu \left(R^{2} + k^{2}\right)}$



$\displaystyle x_{stop} = x_{0} + \frac{k^{2} \left(- R \omega_{0} + v_{0}\right) \left(2 R^{2} v_{0} + R k^{2} \omega_{0} + k^{2} v_{0}\right)}{2 g \mu \left(R^{2} + k^{2}\right)^{2}}$



$\displaystyle v_{stop} = \frac{R \left(R v_{0} + k^{2} \omega_{0}\right)}{R^{2} + k^{2}}$



$\displaystyle \omega_{stop} = \frac{R v_{0} + k^{2} \omega_{0}}{R^{2} + k^{2}}$



$\displaystyle v_{stop} - R\omega_{stop} = 0$

