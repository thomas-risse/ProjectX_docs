---
icon: simple/markdown
---

# Rattle

## Description

The rattle object is depicted in the following schematic, in which strings are along the normal plane, with their cross-sections shown in blue.
The rattle, in red, is of mass $m$ and can be connected to multiple strings (4 in the schematic).
For $N$ connected string, the rattle shape is described by two vectors $h_{\rm top}$ and $h_{\rm bottom}$ describing the positions of the rattle boundaries when it is in its rest state.

When strings collide with the rattle, a force deriving from a contact potential (power law) is applied on both the string and the rattle.
The rattle is supposed to be interacting point-wise with each string (zero length in the normal plane of the schematic).

<figure markdown="span">

![Image title](media/rattle/dessin_rattle.png){ width="300" }

<figcaption>Rattle schematic. </figcaption>

</figure>

Under the previous description, the rattle is a 1 d.o.f system described by its
displacement in the vertical direction. Its state is

$$
    \alpha = [q, p]^\intercal,
$$

but the collision potential and associated force are also functions of the displacements of the strings
evaluated at the connection point. These displacements are grouped in vector $q_{s}$. The concatenation of $q$ and $q_s$ is also used:

$$
    q_{\rm full} = [q, q_s^\intercal]^\intercal
$$

Considering a common contact parameters $k_c$ and $\alpha_c$ for each boundaries of the rattle, the collision potential writes

$$
    E_c(q, q_s) = \frac{1}{\alpha_c + 1} \vert (q_s -q - h_{\rm top})_{>0} ^{\alpha_c+1} + (-q_s + q - h_{\rm bottom})_{>0} ^{\alpha_c+1} \vert,
$$

where exponentiation is meant element-wise and $>0$ subscripts is a shortcut for the heavyside function.

The force applied on the rattle and on each strings is

$$
    F_c(q, q_s) = \nabla E_c.
$$

## Solving with SAV

As a first way to solve the nonlinear connection, SAV can be used. This has the advantage
of producing an explicit scheme, but will probably suffer from auxiliary variable drift issues.

In the absence of a linear stiffness term, the SAV scheme for the rattle writes

$$
\begin{align*}
 & m \delta_{tt} q^n = -g^n_0 \mu_{t+} r^{n-\frac{1}{2}}, \\
 & \delta_{t+} r^{n-\frac{1}{2}} = \frac{1}{2 dt} (g^n)^\intercal \left(q_{\rm full}^{n+1} - q_{\rm full}^{n-1}\right),
\end{align*}
$$

where $g^n = \frac{F_c(q_{\rm full}^n)}{\sqrt{2 E_c(q_{\rm full}^n)}}$ for the standard SAV scheme.

The effect of the connection on the connected strings can be thought off as (vector of) an additional external force writing

$$
    f_{\rm ext}^n =  -g^n_{1, N} \mu_{t+} r^{n-\frac{1}{2}}.
$$

From the $q^n$ update, it is seen that $q^{n+1}$ can be written as

$$
    q^{n+1} = 2 q^n - q^{n-1} - \frac{dt^2}{m}g^n_0 \mu_{t+} r^{n-\frac{1}{2}} = q^{n+1}_{\rm int} - \frac{dt^2}{m}g^n_0 \mu_{t+} r^{n-\frac{1}{2}},
$$

For the single string, a similar relationship was obtained for the next displacement based on a applied external force.
Following these relationships, it is possible to write

$$
    q_{\rm full}^{n+1} = q_{\rm full, int}^{n+1} - B g^n \mu_{t+} r^{n-\frac{1}{2}}.
$$

with $q_{\rm full, int}^{n+1}$ a history variable (computed explicitly from last state), and $B$ a diagonal matrix, usually constant.

Using this equation together with the auxiliary variable update equation yields the explicit update rule for $r^{n + \frac{1}{2}}$:

$$
\left(1 + C\right)r^{n+\frac{1}{2}} = \left(1 - C\right)r^{n-\frac{1}{2}} + \frac{1}{2} (g^n)^\intercal \left(q_{\rm full, int}^{n+1} - q^{n-1}_{\rm full}\right)
$$

with

$$
    C =\frac{1}{4} (g^n)^\intercal B g^n.
$$  

This update is therefore explicit. Once $r^{n+\frac{1}{2}}$ is known, $q_{\rm full}^{n+1}$ can be updated.

## Solving with discrete gradient

An alternate algorithm can be build around a discrete gradient method. In this case,

$$
    f_{\rm full, ext} = \nabla^d E_c\left(q_{\rm full}^n, q_{\rm full}^{+1}\right),
$$

with $\nabla^d$ a discrete gradient satisfying

$$
\begin{align*}
   &\nabla^d E_c\left(q_{\rm full}^n, q_{\rm full}^{n+1}\right)^\intercal (q_{\rm full}^{n+1} - q_{\rm full}^{n}) = E_c(q_{\rm full}^{n+1}) - E_c (q_{\rm full}^{n}),\\
   &\nabla^d E_c\left(q_{\rm full}^n, q_{\rm full}^{n}\right) = \nabla E_c(q_{\rm full}^n).
\end{align*}
$$

Several discrete gradient definitions satisfy the previous properties.
In the following, we detail the resulting algorithm for two choices.

### Midpoint discrete gradient

The midpoint discrete gradient for a given potential $H$ and state $\alpha$ writes

$$
    \nabla^dH(\alpha, \alpha^{n+1}) = \nabla(\mu_{t+} \alpha^n) + \frac{H(\alpha^{n+1}) - H(\alpha^n) - \nabla H (\mu_{t+} \alpha^n)^\intercal (\alpha^{n+1} - \alpha^n)}{(\alpha^{n+1} - \alpha^n)^\intercal (\alpha^{n+1} - \alpha^n)} (\alpha^{n+1} - \alpha^n),
$$

from its definition, it can be rightly suspected to be a pain to implement, as the formula is big, and even worse for the Jacobian associated to it:

It also suffers from a singularity when $\alpha^{n+1} = \alpha^n$, which must be taken care off numerically.

In the separable Hamiltonian case,

### Itoh-Abe discrete gradient
