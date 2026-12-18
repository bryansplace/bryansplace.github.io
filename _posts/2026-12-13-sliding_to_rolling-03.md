---
title: SymPy Sliding to Rolling Part 3
date: 2026-12-13
layout: post
published: True
---

# Sliding to rolling with SymPy  
## Part 3 sphere

Here, we solve the equations of motion for a sphere sliding on a horizontal surface. 

**Method **

1. Write the friction law and Newton's laws (force and torque) as equations.
2. Solve the equations for the accelerations.
3. Integrate to get velocity, spin and position as functions of time.
4. Solve "contact point at rest relative to the surface" for the time sliding ends, `t_stop`.
5. Substitute `t_stop` into position and velocity to get the state at the end of sliding.

**Meaning of "stop".** In the context of the sliding sphere, 'stop' is the point where the sphere stops sliding and starts rolling. The sphere stops *sliding* and starts *rolling*, `t_stop`, is the instant the contact point comes to rest relative to the surface.

**Conventions**

- x and y are horizontal, z is up. Spin components are positive by the right-hand rule about each axis.
- A body rolling in the +x direction has positive spin about y, with v = Rω.
- Friction opposes the velocity of the contact point relative to the surface, called the *slip velocity* u. The friction force has constant magnitude μN with N = mg, because the surface is horizontal and there is no vertical motion.
- Moment of inertia: I = m k², with k the radius of gyration. The shape enters only through k.

| Shape | k² / R² |
|---|---|
| Solid sphere | 2/5 |
| Thin hollow sphere | 2/3 |

## Setup

To perform the symbolic maths, SymPy needs to define the symbols. 


The symbols `t`, `m`, `g`, `mu`, `R` and `k` are declared `positive=True`, which lets SymPy simplify square roots and signs without extra assumptions. `s` is a dummy variable used inside integrals, so that `t` only appears as an upper limit.

The function `show(label, expr)` just prints a labelled equation in LaTeX in a jupyter notebook. 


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
# Model 3: sliding sphere

The sphere is a three-dimensional body whose centre moves in the horizontal plane. The state is:

- centre velocity components $v_x, v_y$,
- spin components $ω_x, ω_y, ω_z$,
- centre position $x, y$.

**Slip velocity of the contact point.** The contact point lies a distance R below the centre. Its velocity is the centre velocity plus the velocity due to spin, written in components:

- $u_x = v_x − R ω_y$
- $u_y = v_y + R ω_x$

For ω_y alone (spin about y) this reduces to the cylinder result u = v − Rω.

**Torque from friction.** Friction components Fₓ and F_y act at the contact point, a distance R below the centre, so

- torque about $ x: τ_x = R F_y$
- torque about $y: τ_y = −R F_x$

The cylinder has the second relation, $τ = −R F$. For $ω_z$, the friction force acts along a line through the vertical axis, so there is no torque about z and ω_z stays constant. It appears in the setup and drops out of the result.

**Friction direction.** For the block and cylinder, the direction was fixed by the assumption u₀ > 0. For the sphere, the direction is not assumed. Friction opposes the slip velocity, with components proportional to $uₓ/|u|$ and $u_y/|u| $ where $|u| = √(uₓ² + u_y ²)$. That the direction stays constant during sliding is derived from the equations in 3c.

## 3a. Symbols and initial slip

All five initial velocity and spin components are free symbols, together with the initial position (x₀, y₀).

The initial slip components u_x₀, u_y₀ and the initial slip speed U₀ = |u₀| are declared as symbols of their own, so that the final formulas stay compact. They are tied to the initial conditions by the kinematic relations above, printed here as the defining relations. Substituting these relations at the end gives the results in terms of v_x₀, v_y₀, ω_x₀, ω_y₀ only.


```python
# Initial conditions
x0, y0 = sp.symbols('x0 y0', real=True)
vx0, vy0 = sp.symbols('vx0 vy0', real=True)
wx0, wy0, wz0 = sp.symbols('omega_x0 omega_y0 omega_z0', real=True)

# initial slip components and slip speed, 
# kept as symbols for compact results
ux0, uy0 = sp.symbols('u_x0 u_y0', real=True)
U0 = sp.symbols('U_0', positive=True)            # U0 = sqrt(ux0**2 + uy0**2)

# defining relations in terms of the initial conditions
slip_x0 = vx0 - R*wy0
slip_y0 = vy0 + R*wx0
slip_speed0 = sp.sqrt(ux0**2 + uy0**2)

show('u_{x0}', slip_x0)
show('u_{y0}', slip_y0)
show('U_0', sp.sqrt(slip_x0**2 + slip_y0**2))
```


$\displaystyle u_{x0} = - R \omega_{y0} + vx_{0}$



$\displaystyle u_{y0} = R \omega_{x0} + vy_{0}$



$\displaystyle U_0 = \sqrt{\left(R \omega_{x0} + vy_{0}\right)^{2} + \left(- R \omega_{y0} + vx_{0}\right)^{2}}$




## 3b. Equations of motion considering friction direction

The friction force has magnitude of μmg and direction opposing the slip direction.

The slip components are unknown functions of time, `ux(t)` and `uy(t)`, and `speed` is |u|.

So, Fₓ = −μmg uₓ/|u| and F_y = −μmg u_y/|u|.

Six equations, six unknowns, solved in a single call:

- friction law (2 equations),
- Newton, translation: Fₓ = m aₓ, F_y = m a_y,
- Newton, rotation with the lever-arm torques: R F_y = m k² αₓ and −R Fₓ = m k² α_y.


```python
ux = sp.Function('u_x', real=True)(t)
uy = sp.Function('u_y', real=True)(t)
speed = sp.sqrt(ux**2 + uy**2)

Fx, Fy, ax, ay, alpha_x, alpha_y = sp.symbols('F_x F_y a_x a_y alpha_x alpha_y')

eqs = [
    sp.Eq(Fx, -mu*m*g*ux/speed),         # friction law, x component
    sp.Eq(Fy, -mu*m*g*uy/speed),         # friction law, y component
    sp.Eq(Fx, m*ax),                     # Newton, x
    sp.Eq(Fy, m*ay),                     # Newton, y
    sp.Eq(R*Fy, m*k**2*alpha_x),         # torque about x
    sp.Eq(-R*Fx, m*k**2*alpha_y),        # torque about y
]
sol = sp.solve(eqs, [Fx, Fy, ax, ay, alpha_x, alpha_y], dict=True)[0]

for name, sym in [('a_x', ax), ('a_y', ay), (r'\alpha_x', alpha_x), (r'\alpha_y', alpha_y)]:
    show(name, sp.simplify(sol[sym]))
```


$\displaystyle a_x = - \frac{g \mu u_{x}{\left(t \right)}}{\sqrt{u_{x}^{2}{\left(t \right)} + u_{y}^{2}{\left(t \right)}}}$



$\displaystyle a_y = - \frac{g \mu u_{y}{\left(t \right)}}{\sqrt{u_{x}^{2}{\left(t \right)} + u_{y}^{2}{\left(t \right)}}}$



$\displaystyle \alpha_x = - \frac{R g \mu u_{y}{\left(t \right)}}{k^{2} \sqrt{u_{x}^{2}{\left(t \right)} + u_{y}^{2}{\left(t \right)}}}$



$\displaystyle \alpha_y = \frac{R g \mu u_{x}{\left(t \right)}}{k^{2} \sqrt{u_{x}^{2}{\left(t \right)} + u_{y}^{2}{\left(t \right)}}}$


## 3c. Slip rates and constant direction

The rate of change of the slip components follows from the kinematic relations differentiated in time:

- duₓ/dt = aₓ − R α_y
- du_y/dt = a_y + R αₓ

These are substituted into the derivative of the slip speed |u| and into the derivatives of the direction cosines uₓ/|u| and u_y/|u|. `rates` is a dictionary that replaces `Derivative(ux, t)` and `Derivative(uy, t)` by their expressions.

Results:

- d|u|/dt = −μg(1 + R²/k²), a constant: the slip speed decreases linearly.
- d(uₓ/|u|)/dt = 0 and d(u_y/|u|)/dt = 0: the slip direction is constant.

The constant direction is a result of the equations, not an input.


```python
dux_dt = sp.simplify(sol[ax] - R*sol[alpha_y])
duy_dt = sp.simplify(sol[ay] + R*sol[alpha_x])
show(r'\frac{du_x}{dt}', dux_dt)
show(r'\frac{du_y}{dt}', duy_dt)

rates = {sp.Derivative(ux, t): dux_dt, sp.Derivative(uy, t): duy_dt}

dspeed_dt = sp.simplify(sp.diff(speed, t).subs(rates))
dir_x     = sp.simplify(sp.diff(ux/speed, t).subs(rates))
dir_y     = sp.simplify(sp.diff(uy/speed, t).subs(rates))

show(r'\frac{d|u|}{dt}', dspeed_dt)
show(r'\frac{d}{dt}\frac{u_x}{|u|}', dir_x)
show(r'\frac{d}{dt}\frac{u_y}{|u|}', dir_y)
```


$\displaystyle \frac{du_x}{dt} = \frac{g \mu \left(- R^{2} - k^{2}\right) u_{x}{\left(t \right)}}{k^{2} \sqrt{u_{x}^{2}{\left(t \right)} + u_{y}^{2}{\left(t \right)}}}$



$\displaystyle \frac{du_y}{dt} = \frac{g \mu \left(- R^{2} - k^{2}\right) u_{y}{\left(t \right)}}{k^{2} \sqrt{u_{x}^{2}{\left(t \right)} + u_{y}^{2}{\left(t \right)}}}$



$\displaystyle \frac{d|u|}{dt} = \frac{g \mu \left(- R^{2} - k^{2}\right)}{k^{2}}$



$\displaystyle \frac{d}{dt}\frac{u_x}{|u|} = 0$



$\displaystyle \frac{d}{dt}\frac{u_y}{|u|} = 0$


## 3d. Velocities, spins and positions

Because uₓ/|u| and u_y/|u| are constant (3c), they keep their initial values during sliding, so the accelerations are constants. The substitution `{ux: ux0, uy: uy0}` evaluates the accelerations with the initial slip, and `.subs(slip_speed0, U0)` replaces √(uₓ₀² + u_y₀²) by the symbol U₀. This is legitimate only because of the result in 3c.

Then the same integrations as in the previous models give vₓ(t), v_y(t), ωₓ(t), ω_y(t), x(t) and y(t). ω_z is constant.


```python
at_start = {ux: ux0, uy: uy0}

ax_c = sol[ax].subs(at_start).subs(slip_speed0, U0)
ay_c = sol[ay].subs(at_start).subs(slip_speed0, U0)
alpha_x_c = sol[alpha_x].subs(at_start).subs(slip_speed0, U0)
alpha_y_c = sol[alpha_y].subs(at_start).subs(slip_speed0, U0)

for name, expr in [('a_x', ax_c), ('a_y', ay_c), (r'\alpha_x', alpha_x_c), (r'\alpha_y', alpha_y_c)]:
    show(name, expr)

vx_t = vx0 + sp.integrate(ax_c, (s, 0, t))
vy_t = vy0 + sp.integrate(ay_c, (s, 0, t))
wx_t = wx0 + sp.integrate(alpha_x_c, (s, 0, t))
wy_t = wy0 + sp.integrate(alpha_y_c, (s, 0, t))
wz_t = wz0

x_t = x0 + sp.integrate(vx_t.subs(t, s), (s, 0, t))
y_t = y0 + sp.integrate(vy_t.subs(t, s), (s, 0, t))

for name, expr in [('v_x(t)', vx_t), ('v_y(t)', vy_t),
                   (r'\omega_x(t)', wx_t), (r'\omega_y(t)', wy_t),
                   ('x(t)', x_t), ('y(t)', y_t)]:
    show(name, sp.simplify(expr))

    
print(x_t)
```


$\displaystyle a_x = - \frac{g \mu u_{x0}}{U_{0}}$



$\displaystyle a_y = - \frac{g \mu u_{y0}}{U_{0}}$



$\displaystyle \alpha_x = - \frac{R g \mu u_{y0}}{U_{0} k^{2}}$



$\displaystyle \alpha_y = \frac{R g \mu u_{x0}}{U_{0} k^{2}}$



$\displaystyle v_x(t) = vx_{0} - \frac{g \mu t u_{x0}}{U_{0}}$



$\displaystyle v_y(t) = vy_{0} - \frac{g \mu t u_{y0}}{U_{0}}$



$\displaystyle \omega_x(t) = - \frac{R g \mu t u_{y0}}{U_{0} k^{2}} + \omega_{x0}$



$\displaystyle \omega_y(t) = \frac{R g \mu t u_{x0}}{U_{0} k^{2}} + \omega_{y0}$



$\displaystyle x(t) = t vx_{0} + x_{0} - \frac{g \mu t^{2} u_{x0}}{2 U_{0}}$



$\displaystyle y(t) = t vy_{0} + y_{0} - \frac{g \mu t^{2} u_{y0}}{2 U_{0}}$


    t*vx0 + x0 - g*mu*t**2*u_x0/(2*U_0)


## 3e. End of sliding

The slip speed follows from integrating its constant rate: |u|(t) = |u₀| + ∫(d|u|/dt) dt. Setting |u|(t) = 0 gives

t_stop = |u₀| / (μg (1 + R²/k²))

which is the cylinder result with |u₀| in place of u₀. Substituting `t_stop` into x(t) and y(t) gives the **stop point coordinates**. They are written as x₀ (or y₀) plus a displacement, with `sp.factor` collecting the displacement into a compact product. The formulas are in terms of vₓ₀, v_y₀, uₓ₀, u_y₀ and U₀, with the last three defined in 3a. The velocities and spins at that instant are the rolling state.

The check at the end confirms that both slip components are zero at `t_stop` once the defining relations of 3a are substituted: the sphere is rolling.


```python
U_t = U0 + sp.integrate(dspeed_dt, (s, 0, t))
t_stop_sph = sp.simplify(sp.solve(sp.Eq(U_t, 0), t)[0])
show('t_{stop}', t_stop_sph)

x_stop_sph  = x0 + sp.factor(sp.simplify(x_t.subs(t, t_stop_sph) - x0))
y_stop_sph  = y0 + sp.factor(sp.simplify(y_t.subs(t, t_stop_sph) - y0))
vx_stop_sph = sp.simplify(vx_t.subs(t, t_stop_sph))
vy_stop_sph = sp.simplify(vy_t.subs(t, t_stop_sph))
wx_stop_sph = sp.simplify(wx_t.subs(t, t_stop_sph))
wy_stop_sph = sp.simplify(wy_t.subs(t, t_stop_sph))

for name, expr in [('x_{stop}', x_stop_sph), ('y_{stop}', y_stop_sph),
                   ('v_{x,stop}', vx_stop_sph), ('v_{y,stop}', vy_stop_sph),
                   (r'\omega_{x,stop}', wx_stop_sph), (r'\omega_{y,stop}', wy_stop_sph),
                   (r'\omega_{z,stop}', wz_t)]:
    show(name, expr)

defs = {ux0: slip_x0, uy0: slip_y0}
ux_stop = sp.simplify((vx_t - R*wy_t).subs(t, t_stop_sph).subs(defs))
uy_stop = sp.simplify((vy_t + R*wx_t).subs(t, t_stop_sph).subs(defs))
show('u_{x,stop}', ux_stop)
show('u_{y,stop}', uy_stop)

print(t_stop_sph)
```


$\displaystyle t_{stop} = \frac{U_{0} k^{2}}{g \mu \left(R^{2} + k^{2}\right)}$



$\displaystyle x_{stop} = - \frac{U_{0} k^{2} \left(- 2 R^{2} vx_{0} + k^{2} u_{x0} - 2 k^{2} vx_{0}\right)}{2 g \mu \left(R^{2} + k^{2}\right)^{2}} + x_{0}$



$\displaystyle y_{stop} = - \frac{U_{0} k^{2} \left(- 2 R^{2} vy_{0} + k^{2} u_{y0} - 2 k^{2} vy_{0}\right)}{2 g \mu \left(R^{2} + k^{2}\right)^{2}} + y_{0}$



$\displaystyle v_{x,stop} = \frac{- k^{2} u_{x0} + vx_{0} \left(R^{2} + k^{2}\right)}{R^{2} + k^{2}}$



$\displaystyle v_{y,stop} = \frac{- k^{2} u_{y0} + vy_{0} \left(R^{2} + k^{2}\right)}{R^{2} + k^{2}}$



$\displaystyle \omega_{x,stop} = \frac{- R u_{y0} + \omega_{x0} \left(R^{2} + k^{2}\right)}{R^{2} + k^{2}}$



$\displaystyle \omega_{y,stop} = \frac{R u_{x0} + \omega_{y0} \left(R^{2} + k^{2}\right)}{R^{2} + k^{2}}$



$\displaystyle \omega_{z,stop} = \omega_{z0}$



$\displaystyle u_{x,stop} = 0$



$\displaystyle u_{y,stop} = 0$


    U_0*k**2/(g*mu*(R**2 + k**2))



```python
g=9.81             # Gravity constant
mu=0.04            # Friction Coefficient
R=4.25*INCH        # Sphere radiu
k=3.2*INCH        #Radius of gyration


U_0=(slip_x0**2 + slip_y0**2)**0.5

t_stop=U_0*k**2/(g*mu*(R**2 + k**2))
```


      Cell In[7], line 2
        mu=0 04            # Friction Coefficient
             ^
    SyntaxError: leading zeros in decimal integer literals are not permitted; use an 0o prefix for octal integers


