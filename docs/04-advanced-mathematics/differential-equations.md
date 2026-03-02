# Differential Equations

A differential equation is an equation that relates a function to its derivatives — its rates of change. If algebra asks "what number satisfies this equation?" then differential equations ask "what *function* satisfies this equation?"

This distinction matters enormously. Most laws of nature are not statements about fixed numbers — they are statements about how things *change*. Newton's second law (F = ma) is a differential equation. So is the equation governing heat flow, population growth, radioactive decay, the spread of disease, the vibration of a guitar string, and the behavior of electrical circuits.

> **The big idea:** Differential equations are the bridge between mathematics and the physical world. They translate "how things change" into precise mathematical language, and solving them tells us "what will happen."

---

## What Is a Differential Equation?

### A Simple Example

Suppose a population P grows at a rate proportional to its current size:

```
dP/dt = kP
```

This says: "the rate of change of P with respect to time equals k times P." It is a differential equation because it involves P and its derivative dP/dt.

The solution is:

```
P(t) = P₀ × e^(kt)
```

where P₀ is the initial population. This is exponential growth (if k > 0) or exponential decay (if k < 0).

### Key Terminology

| Term | Meaning | Example |
|------|---------|---------|
| **Order** | Highest derivative that appears | dP/dt = kP is first-order; d²y/dx² + y = 0 is second-order |
| **Linear** | The unknown function and its derivatives appear linearly (no squares, products, etc.) | y'' + 3y' + 2y = sin(x) is linear |
| **Nonlinear** | The unknown function appears nonlinearly | y' = y² is nonlinear |
| **ODE** | Ordinary differential equation: one independent variable | dy/dx = x + y |
| **PDE** | Partial differential equation: multiple independent variables | du/dt = k(d²u/dx²) |

---

## Ordinary Differential Equations (ODEs)

### First-Order ODEs

#### Separable Equations

A separable equation can be written as:

```
dy/dx = f(x) × g(y)
```

You solve it by separating variables — putting all y terms on one side and all x terms on the other:

```
dy/g(y) = f(x) dx
```

Then integrate both sides.

**Example:** Solve dy/dx = xy.

```
dy/y = x dx
ln|y| = x²/2 + C
y = Ae^(x²/2)    where A = ±e^C
```

#### Linear First-Order ODEs

A linear first-order ODE has the form:

```
dy/dx + P(x)y = Q(x)
```

The solution uses an **integrating factor** μ(x) = e^(∫P(x)dx):

```
y = (1/μ) ∫ μQ(x) dx
```

**Example:** Solve dy/dx + 2y = 6.

- Integrating factor: μ = e^(∫2dx) = e^(2x)
- Multiply both sides: d/dx(e^(2x) × y) = 6e^(2x)
- Integrate: e^(2x) × y = 3e^(2x) + C
- Solution: y = 3 + Ce^(-2x)

As t → ∞, the solution approaches y = 3 regardless of initial conditions. This is the **steady state**.

> **Physical intuition:** Linear first-order ODEs model systems with a forcing term (Q) and a damping/decay term (Py). The integrating factor technique works because it converts the left side into an exact derivative.

### Second-Order Linear ODEs

#### The Spring-Mass System

The most important second-order ODE models a mass on a spring:

```
m × d²x/dt² + c × dx/dt + k × x = F(t)
```

where:
- m = mass
- c = damping coefficient (friction)
- k = spring constant
- F(t) = external force
- x(t) = position

This single equation describes an enormous range of physical phenomena: mechanical vibrations, electrical circuits (RLC circuits), acoustic resonance, and seismology.

#### The Homogeneous Case: F(t) = 0

Without external forcing:

```
mx'' + cx' + kx = 0
```

The behavior depends on the **characteristic equation** mr² + cr + k = 0:

| Discriminant (c² - 4mk) | Type | Behavior |
|--------------------------|------|----------|
| > 0 | Overdamped | Slow exponential decay, no oscillation |
| = 0 | Critically damped | Fastest decay without oscillation |
| < 0 | Underdamped | Oscillation with decaying amplitude |

When c = 0 (no friction):

```
x(t) = A cos(ωt + φ)    where ω = √(k/m)
```

This is **simple harmonic motion** — the mathematical foundation of all oscillatory phenomena.

> **The key insight:** The same equation describes a pendulum, a vibrating string, an LC circuit, and the oscillation of atoms in a crystal. Mathematics reveals that these physically different systems are mathematically identical.

---

## The Existence and Uniqueness Theorem

### What It Guarantees

For the initial value problem dy/dx = f(x, y) with y(x₀) = y₀:

If f and ∂f/∂y are continuous near (x₀, y₀), then there exists a **unique** solution in some interval around x₀.

### Why This Matters

Without existence, you might be trying to solve an equation that has no solution. Without uniqueness, the equation would not make useful predictions — two different futures would be possible from the same starting point.

> **Contrast with real life:** In Newtonian mechanics, the existence and uniqueness theorem guarantees determinism: if you know the current state of a system, its future is uniquely determined. This is the mathematical foundation of the clockwork universe.

### When It Fails

Consider dy/dx = y^(2/3) with y(0) = 0.

Both y(t) = 0 and y(t) = (t/3)³ are solutions! The function f(x,y) = y^(2/3) has ∂f/∂y = (2/3)y^(-1/3), which is not continuous at y = 0. The theorem's conditions are violated, and indeed uniqueness fails.

---

## Systems of ODEs

### From Higher-Order to Systems

Any higher-order ODE can be converted to a system of first-order ODEs. The second-order equation:

```
x'' + 3x' + 2x = 0
```

becomes the system:

```
x' = v
v' = -2x - 3v
```

by introducing v = x' as a new variable.

### Phase Portraits

A system of two first-order ODEs:

```
dx/dt = f(x, y)
dy/dt = g(x, y)
```

defines a **vector field** in the (x, y) plane. Solutions trace curves called **trajectories** or **orbits**. The picture of all trajectories is a **phase portrait**.

### Types of Equilibria

An equilibrium point is where f(x,y) = 0 and g(x,y) = 0 (the system is at rest). Nearby trajectories reveal the equilibrium's nature:

| Type | Behavior | Physical Example |
|------|----------|-----------------|
| **Stable node** | All trajectories approach | A ball at the bottom of a bowl |
| **Unstable node** | All trajectories move away | A ball on top of a hill |
| **Saddle point** | Some approach, some diverge | A mountain pass |
| **Stable spiral** | Spirals inward | Damped oscillation |
| **Unstable spiral** | Spirals outward | Amplifying oscillation |
| **Center** | Closed orbits | Undamped oscillation (no friction) |

Phase portraits give a qualitative picture of a system's behavior without solving the equations explicitly. This is invaluable when exact solutions are impossible.

---

## Modeling with Differential Equations

### Population Growth

**Exponential growth** (unlimited resources):
```
dP/dt = rP     →     P(t) = P₀e^(rt)
```

**Logistic growth** (limited resources):
```
dP/dt = rP(1 - P/K)     →     P(t) = K / (1 + ((K - P₀)/P₀)e^(-rt))
```

where K is the carrying capacity. The population grows exponentially at first, then slows and levels off at K.

> **Real-world application:** The logistic model applies to bacterial colonies in a petri dish, fish populations in a lake, adoption of new technologies, and the spread of rumors.

### Newton's Law of Cooling

The rate of temperature change is proportional to the difference from ambient temperature:

```
dT/dt = -k(T - T_ambient)
```

Solution: T(t) = T_ambient + (T₀ - T_ambient)e^(-kt)

This is used in forensic science to estimate time of death, in cooking to predict when food reaches the right temperature, and in engineering to design cooling systems.

### The SIR Epidemiological Model

The SIR model divides a population into three groups:

- **S** (Susceptible) — can catch the disease
- **I** (Infected) — currently infected and contagious
- **R** (Recovered) — immune after recovery

The system:

```
dS/dt = -βSI
dI/dt = βSI - γI
dR/dt = γI
```

where β is the transmission rate and γ is the recovery rate.

The **basic reproduction number** R₀ = β/γ determines whether an epidemic spreads:

| R₀ | Outcome |
|----|---------|
| R₀ < 1 | Disease dies out |
| R₀ = 1 | Endemic equilibrium |
| R₀ > 1 | Epidemic spreads |

This model was central to public health policy during COVID-19. Masks, social distancing, and vaccination all work by reducing the effective R₀ below 1.

### Radioactive Decay

```
dN/dt = -λN     →     N(t) = N₀e^(-λt)
```

The half-life t₁/₂ = ln(2)/λ is the time for half the material to decay. This is the basis of carbon-14 dating, nuclear medicine, and nuclear power.

---

## Partial Differential Equations (PDEs)

PDEs involve functions of multiple variables and their partial derivatives. They are the equations of physics.

### The Heat Equation

```
∂u/∂t = k × ∂²u/∂x²
```

This describes how temperature u(x, t) changes over time and space. Heat flows from hot to cold, and the rate depends on the curvature of the temperature profile.

**Key properties:**
- Solutions smooth out over time — sharp temperature differences diffuse
- The maximum temperature decreases (or stays the same) over time
- Solutions can be built from Fourier series

### The Wave Equation

```
∂²u/∂t² = c² × ∂²u/∂x²
```

This describes vibrating strings, sound waves, electromagnetic waves, and water waves. The constant c is the wave speed.

**Key properties:**
- Solutions propagate as traveling waves
- The solution at any point depends only on a finite "domain of dependence" (information travels at speed c)
- Superposition: waves pass through each other

> **The contrast:** The heat equation is **parabolic** (diffusive, smoothing). The wave equation is **hyperbolic** (propagating, preserving). They represent fundamentally different physical phenomena, and this difference shows up in the mathematical structure.

### Laplace's Equation

```
∂²u/∂x² + ∂²u/∂y² = 0
```

This describes steady-state (time-independent) phenomena: gravitational potential, electrostatic potential, steady temperature distributions. Solutions are called **harmonic functions** and have remarkable properties — for instance, the value at any point equals the average over any surrounding circle.

### The Big Three

| Equation | Type | Models |
|----------|------|--------|
| Heat equation | Parabolic | Diffusion, heat flow, probability |
| Wave equation | Hyperbolic | Vibration, sound, light, water waves |
| Laplace's equation | Elliptic | Steady-state potential, equilibrium |

Nearly every PDE in physics is related to one of these three archetypes.

---

## Numerical Methods

Most differential equations cannot be solved exactly. Numerical methods approximate solutions using computers.

### Euler's Method

The simplest numerical method. Given dy/dx = f(x, y) and y(x₀) = y₀:

```
y_{n+1} = y_n + h × f(x_n, y_n)
```

where h is the step size.

**Intuition:** Follow the tangent line for a small step, then recalculate the slope and take another step.

**Pros:** Simple to implement.
**Cons:** Inaccurate unless h is very small; accumulates error.

### Runge-Kutta Methods

The fourth-order Runge-Kutta method (RK4) is the workhorse of numerical ODE solving:

```
k₁ = f(x_n, y_n)
k₂ = f(x_n + h/2, y_n + h×k₁/2)
k₃ = f(x_n + h/2, y_n + h×k₂/2)
k₄ = f(x_n + h, y_n + h×k₃)
y_{n+1} = y_n + (h/6)(k₁ + 2k₂ + 2k₃ + k₄)
```

**Intuition:** Instead of following one tangent line, sample the slope at four points and take a weighted average. This dramatically improves accuracy.

| Method | Error per step | Error after N steps |
|--------|---------------|-------------------|
| Euler | O(h²) | O(h) |
| RK2 (Midpoint) | O(h³) | O(h²) |
| RK4 | O(h⁵) | O(h⁴) |

RK4 is so accurate that doubling the number of steps improves the answer by a factor of 16.

### Modern Approaches

- **Adaptive step-size methods:** Automatically adjust h to maintain a desired accuracy. Small steps where the solution changes rapidly, large steps where it's smooth.
- **Implicit methods:** Required for **stiff** equations (where some components change much faster than others). Chemical kinetics and circuit simulation often produce stiff systems.
- **Finite element methods:** For PDEs, divide the domain into small elements and approximate the solution on each element. Used for structural analysis, fluid dynamics, and electromagnetics.

---

## Chaos Theory

### Sensitivity to Initial Conditions

In 1963, meteorologist Edward Lorenz discovered that tiny changes in initial conditions could lead to vastly different outcomes in weather simulations. This is the **butterfly effect**: a butterfly flapping its wings in Brazil could theoretically cause a tornado in Texas.

### The Lorenz System

Lorenz studied the simplified system:

```
dx/dt = σ(y - x)
dy/dt = x(ρ - z) - y
dz/dt = xy - βz
```

with parameters σ = 10, ρ = 28, β = 8/3. The solutions trace a strange, never-repeating pattern in 3D space called the **Lorenz attractor** — shaped like a butterfly.

### What Makes a System Chaotic?

A chaotic system has three properties:

1. **Sensitivity to initial conditions:** Tiny differences grow exponentially over time.
2. **Topological mixing:** Trajectories that start in any region eventually visit every other region.
3. **Dense periodic orbits:** Periodic orbits are densely packed (but the system almost never follows one exactly).

### Deterministic but Unpredictable

Chaotic systems are **deterministic** — governed by exact equations with no randomness. Yet they are **practically unpredictable** because:

- Any measurement has finite precision
- Tiny measurement errors grow exponentially
- After enough time, the prediction is no better than a random guess

This is why weather forecasts are unreliable beyond about 10 days, even though the atmosphere obeys deterministic physics.

> **The key insight:** Chaos shows that determinism does not imply predictability. Simple equations can produce behavior so complex that it is effectively random. This was one of the most profound intellectual shifts of the 20th century.

### Where Chaos Appears

| System | Chaotic Behavior |
|--------|-----------------|
| Weather | Long-term unpredictability |
| Turbulent fluid flow | Irregular, seemingly random motion |
| Double pendulum | Wildly different trajectories from similar starts |
| Population dynamics | Unpredictable boom-bust cycles |
| Heart rhythms | Ventricular fibrillation as cardiac chaos |
| Planetary orbits | Long-term instability of the solar system |
| Stock markets | Apparent randomness from deterministic trading rules |

---

## Differential Equations in Modern Mathematics and Science

### Neural ODEs

A recent innovation in AI: instead of defining a neural network as discrete layers, define it as a continuous dynamical system:

```
dh/dt = f(h, t, θ)
```

where h is the hidden state and θ are learnable parameters. The forward pass is an ODE solve, and backpropagation uses the **adjoint method** to compute gradients efficiently.

Neural ODEs can model continuous-time dynamics, use adaptive computation (more steps for harder inputs), and have constant memory cost regardless of depth.

### Climate Modeling

Global climate models solve coupled PDEs for:
- Atmospheric fluid dynamics (Navier-Stokes equations)
- Ocean circulation
- Radiative transfer (how energy moves through the atmosphere)
- Ice sheet dynamics

These systems involve millions of coupled differential equations solved on supercomputers.

### Quantum Mechanics

The Schrodinger equation:

```
iℏ × ∂Ψ/∂t = HΨ
```

is the fundamental equation of quantum mechanics. It is a PDE whose solutions Ψ(x, t) are wave functions that describe the probability amplitudes of quantum states.

---

## Summary

| Concept | Key Idea |
|---------|----------|
| Differential equation | Equation relating a function to its derivatives |
| ODE vs PDE | One independent variable vs. multiple |
| Separable equations | Separate variables and integrate |
| Linear ODEs | Integrating factors, characteristic equations |
| Existence/uniqueness | Guarantees solutions exist and are determined by initial conditions |
| Phase portraits | Qualitative picture of system behavior |
| SIR model | Mathematical framework for epidemiology |
| Heat equation | Diffusion and smoothing |
| Wave equation | Propagation and vibration |
| Numerical methods | Euler, Runge-Kutta for computer solutions |
| Chaos | Deterministic unpredictability from sensitivity to initial conditions |

> **The big picture:** Differential equations are the language in which nature speaks. Newton's laws, Maxwell's equations, the Schrodinger equation, Einstein's field equations, and the equations of fluid dynamics are all differential equations. Learning to formulate, solve, and interpret differential equations is learning to read the mathematical book of nature. In an age where simulation and modeling drive everything from drug design to climate policy, differential equations are more relevant than ever.

---

*Previous: [Topology](topology.md)*
