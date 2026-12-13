---
title: SymPy Sliding to rolling Part 1
date: 2026-12-09
layout: post
published: true
---

# Sliding to rolling with SymPy: 
# Part 1 Sliding block

I have built a sympy model to derive the equations of the motion of a symetric bowling ball sliding down the bowling lane.

In order to better understand Sympy, I first use it to model a sliding block which, due to the friction, just slows down to a stop.

In part 2, I add rotation in one plane to model a sliding cylinder. In part 3, I add another dimension to model a sliding sphere.

**Method (identical in all three models)**

1. Write the friction law and Newton's laws (force and torque) as equations.
2. Solve the equations for the accelerations.
3. Integrate to get velocity, spin and position as functions of time.
4. Solve "contact point at rest relative to the surface" for the time sliding ends, `t_stop`.
5. Substitute `t_stop` into position and velocity to get the state at the end of sliding.




## Setup

The function`show(label, expr)` just prints an expression as an equation in LaTeX. 

In SymPy, symbolic variables  have to been declared. 

The symbols `t`, `m`, `g`, `mu`,  are declared `positive=True`, which lets SymPy simplify square roots and signs without extra assumptions. `s` is a dummy variable used inside integrals, so that `t` only appears as an upper limit.


```python
import sympy as sp
from IPython.display import display, Math

def show(label, expr):
    display(Math(label + ' = ' + sp.latex(expr)))

t = sp.symbols('t')                                  # time
s = sp.symbols('s')                                  # dummy integration variable
m, g, mu = sp.symbols('m g mu', positive=True)       # mass, gravity, friction coefficient
```

---
# Model 1: sliding block



## 1a. Equations of motion

Two equations, one unknown force:

- **Friction law:** with v > 0, friction points in −x and has magnitude μmg, so F = −μmg.
- **Newton's second law:** F = m a.

`sp.solve(eq_friction, F)` returns a list, hence `[0]`. Substituting the friction force into Newton's law and solving for `a` gives the acceleration. The mass cancels.


```python
v0 = sp.symbols('v0', positive=True)     # initial velocity, > 0 by assumption
x0 = sp.symbols('x0', real=True)         # initial position
F, a = sp.symbols('F a')                 # friction force, acceleration

eq_friction = sp.Eq(F, -mu*m*g)
eq_newton   = sp.Eq(F, m*a)

F_sol = sp.solve(eq_friction, F)[0]
a_sol = sp.solve(eq_newton.subs(F, F_sol), a)[0]

show('F', F_sol)
show('a', a_sol)
```


$\displaystyle F = - g m \mu$



$\displaystyle a = - g \mu$


## 1b. Velocity and position

The acceleration is constant, so velocity is linear in time and position is quadratic. Each integral runs from 0 to `t` with the dummy variable `s`. In the second integral, `v_t.subs(t, s)` renames the variable inside the integrand so that the integration variable and the limit do not clash.


```python
v_t = v0 + sp.integrate(a_sol, (s, 0, t))
x_t = x0 + sp.integrate(v_t.subs(t, s), (s, 0, t))

show('v(t)', v_t)
show('x(t)', x_t)
```


$\displaystyle v(t) = - g \mu t + v_{0}$



$\displaystyle x(t) = - \frac{g \mu t^{2}}{2} + t v_{0} + x_{0}$


## 1c. End of motion

Motion ends when v = 0. `sp.solve` is given the equation explicitly (`sp.Eq(v_t, 0)`) and the unknown explicitly (`t`); without these, SymPy chooses a variable by itself. Substituting `t_stop` into `x(t)` gives the stopping position:

- t_stop = v₀ / (μg)
- x_stop = x₀ + v₀² / (2μg)


```python
t_stop_block = sp.solve(sp.Eq(v_t, 0), t)[0]
x_stop_block = sp.simplify(x_t.subs(t, t_stop_block))

show('t_{stop}', t_stop_block)
show('x_{stop}', x_stop_block)
```


$\displaystyle t_{stop} = \frac{v_{0}}{g \mu}$



$\displaystyle x_{stop} = x_{0} + \frac{v_{0}^{2}}{2 g \mu}$

