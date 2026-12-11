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

### Rewriting of the Hamiltonian

The Hamiltonian is not separable as a function of the strings and rattle displacements individually.
It is however separable when written as a function of the individual string-rattle displacement differences. Consider the change of variable
$$
\eta = X q_{\rm full}, \quad X =
\begin{bmatrix}
-1 & 1 & 0 & 0 & 0 \\\
-1 & 0 & 1 & 0 & 0  \\\
-1 & 0 & 0 & \ddots & 0 \\\
-1 & 0 & 0 & 0 & 1 \\\
\end{bmatrix} \in \mathbb{R}^{N, N+1}.
$$

Then,

$$
    E_c(q, q_s) = \overline E_c(\eta = X q_{\rm full}) = \frac{1}{\alpha_c + 1} \sum_{i=0}^N  \vert (\eta_i - h_{\rm top, i})_{>0} ^{\alpha_c+1} + (-\eta - h_{\rm bottom, i})_{>0} ^{\alpha_c+1} \vert,
$$

and

$$
    \nabla E_c(q_{\rm full}) = X^\intercal \nabla \overline E_c(X q_{\rm full}).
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

### Definition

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

### Generality about solving method

Discrete gradient methods will give result in implicit scheme and necessitate nonlinear system solving.
For the studied system, they will result in a system of the form

$$
    q_{\rm full}^{n+1} - q_{\rm full, int}^{n+1} + B f^n(q_{\rm full}^{n+1}) = 0,
$$

where $f^n$ will depend on the chosen discrete gradient. Subscript $n$ indicates that $f^n$ is
parametrized by the history (previous states of the system). The associated Jacobian matrix is

$$
 J = \mathbb I + B f'(q_{\rm full}^{n+1}).
$$

A standard Newton iteration necessitate one evaluation of the system, and one linear system solve with left-hand matrix $J$.
The shape of $J$ is that of a diagonal matrix + the shape of $f'$.

### Midpoint discrete gradient

The midpoint discrete gradient for a given potential $H$ and state $\alpha$ writes

$$
    \nabla^dH(\alpha, \alpha^{n+1}) = \nabla(\mu_{t+} \alpha^n) + \frac{H(\alpha^{n+1}) - H(\alpha^n) - \nabla H (\mu_{t+} \alpha^n)^\intercal (\alpha^{n+1} - \alpha^n)}{(\alpha^{n+1} - \alpha^n)^\intercal (\alpha^{n+1} - \alpha^n)} (\alpha^{n+1} - \alpha^n),
$$

from its definition, it can be rightly suspected to be a pain to implement, as the formula is big, and even worse for the Jacobian associated to it:

It also suffers from a singularity when $\alpha^{n+1} = \alpha^n$, which must be taken care off numerically.

### Itoh-Abe discrete gradient

The Itoh-Abe discrete gradient writes

$$
    \begin{equation*}
  \nabla^d H (\alpha^n, \alpha^{n+1}) = 
  \begin{bmatrix}
    \frac{H\left(\alpha^{n+1}_1, \alpha^{n}_2, ..., \alpha^{n}_{N}\right) - H\left(\alpha^n\right)
    }{ \alpha^{n+1}_1 - \alpha^n_1} \\
    \frac{H\left(\alpha^{n+1}_1, \alpha^{n+1}_2, ..., \alpha^{n}_{N}\right) - H\left(\alpha^{n+1}_1, \alpha^{n}_2, ..., \alpha^{n}_{N}\right)}{ \alpha^{n+1}_2 -\alpha^n_2} \\
    \vdots \\
    \frac{H(\alpha^{n+1}) - H\left(\alpha^{n+1}_1, ..., \alpha^{n+1}_{N-1}, \alpha^{n}_{N}\right)}{ \alpha^{n+1}_{N}-  \alpha^n_{N}} \\
  \end{bmatrix}.
\end{equation*}
$$

It does not require an evaluation of the continuous gradient.
In its presented form, it is not symmetric ($\nabla^d H (\alpha^n, \alpha^{n+1}) \neq \nabla^d H (\alpha^{n+1}, \alpha^{n})$), meaning that it only allows for first order accuracy.
However, it can be made symmetric by averaging:

$$
\nabla^d_{sym} H (\alpha^n, \alpha^{n+1}) = \frac{1}{2}\left(\nabla^d H (\alpha^n, \alpha^{n+1}) + \nabla^d H (\alpha^{n+1}, \alpha^{n})\right).
$$

If the continuous time Hamiltonian is separable, the Itoh-Abe discrete gradient reduces to

$$
\begin{equation*}
\nabla^d H (\alpha^n, \alpha^{n+1}) =
\begin{bmatrix}
\frac{H_1\left(\alpha^{n+1}_1\right) - H\left(\alpha_1^n\right)
}{ \alpha^{n+1}_1 - \alpha^n_1} \\
\frac{H_2\left(\alpha^{n+1}_2\right) - H\left(\alpha_2^n\right)
}{ \alpha^{n+1}_2- \alpha^n_2}\\
\vdots \\
\frac{H_N\left(\alpha^{n+1}_N\right) - H\left(\alpha_N^n\right)
}{ \alpha^{n+1}_N- \alpha^n_N}\\
\end{bmatrix},
\end{equation*}
$$

and is naturally symmetric (and thus second order accurate).

### Our case: separable Hamiltonian after a linear change of variable

If the Hamiltonian is separable after a change of variable, as in our case, the above discrete gradient can be modified to (dropping the dependency on previous state in the writing)

$$
    \begin{equation*}
f^n(q_{\rm full}^{n+1}) = \nabla^d E_c (q_{\rm full}^n, q_{\rm full}^{n+1}) =
X^\intercal
\begin{bmatrix}
\frac{H_1\left(\eta^{n+1}_1\right) - H\left(\eta_1^n\right)
}{ \eta^{n+1}_1 - \eta^n_1} \\
\frac{H_2\left(\eta^{n+1}_2\right) - H\left(\eta_2^n\right)
}{ \eta^{n+1}_2- \eta^n_2}\\
\vdots \\
\frac{H_N\left(\eta^{n+1}_N\right) - H\left(\eta_N^n\right)
}{ \eta^{n+1}_N- \eta^n_N}\\
\end{bmatrix}
= X \overline{\nabla ^d E_c}(\eta^{n+1})
, \quad \eta^n= X q_{\rm full}^n.
\end{equation*}
$$

Choosing this discrete gradient, the Jacobian writes

$$
    (f^n)' = X^\intercal \overline{\nabla ^d E_c}'(X q_{\rm full}^{n+1}) X,
$$

where $\overline{\nabla ^d E_c}'$ is the diagonal Jacobian matrix of the separable Hamiltonian discrete gradient.

<!-- $$
    \overline{\nabla ^d E_c}'(X q_{\rm full}^{n+1}) = 
    {\rm diag}\left(\nabla^2 \overline E_c (X q_{\rm full}^{n+1}) \right).
$$ -->

The Jacobian matrix has the shape of $X^\intercal X$, that is a arrowhead matrix.

### Solving procedure

Using the previous D.G., the nonlinear system to solve can first be rewritten on the $n$ interpenetration variables:
$$
\begin{align}
& X\left(q_{\rm full}^{n+1} - q_{\rm full, int}^{n+1} + B f^n(q_{\rm full}^{n+1})\right) = 0, \\\
\Longleftrightarrow & \eta^{n+1} - \eta^{n+1}_{int} + X B X^\intercal \overline{\nabla ^d E_c}(\eta^{n+1}) = 0,
\end{align}
$$

From the definition of $X$, and using the fact that $B$ is diagonal,

$$
 XBX^\intercal = B_{1, N+1} + B_0 \mathbf 1_N \mathbf 1_N^\intercal,
$$

which is a rank one perturbation of a diagonal matrix.

The Jacobian is

$$
\begin{align}
   J &= I + XBX^\intercal \overline{\nabla ^d E_c}', \\\
   &= I + \left( B_{1, N+1} + B_0 \mathbf 1_N \mathbf 1_N^\intercal \right) \overline{\nabla ^d E_c}', \\\
   &= \underbrace{\left( I + B_{1, N+1}  \overline{\nabla ^d E_c}' \right)}_A + B_0 \mathbf 1_N \mathbf 1_N^\intercal  \overline{\nabla ^d E_c}'.
\end{align}
$$

and can be inverted explicitly using the Shermann-Morrison formula

$$
    J^{-1} = A^{-1} - \frac{A^{-1} B_0 \mathbf 1_N \mathbf 1_N^\intercal  \overline{\nabla ^d E_c}' A^{-1}}{1 + B_0 \mathbf 1_N^\intercal  \overline{\nabla ^d E_c}' A^{-1} \mathbf 1_N }
$$

# Example sounds

The following sounds are obtained for a single string connected to a single rattle.
The base set of parameters is as below:

``` Cpp
float f0 = 80;
float beta = 2e-4;
float t60_0 = 15;
float brightness = 0.7;

connection.position = 0.8;

rattle.set_mass(1);
rattle.set_kc(1e8);
```

Different settings corresponding to various values of the rattle boundaries and exponents are explored below.
Using the base settings without connecting the rattle to the string results in the following sound (velocity):
![type:audio](./media/rattle/sample_base.wav)

## Zero-length linear rattle

With the additional settings,

``` Cpp
connection.lowerBound = -0.f;
connection.higherBound = 0.f;
rattle.set_alphac(1);
```

the system is fully linear. With the above settings, the output sound is
![type:audio](./media/rattle/sample_linear_1e8.wav)

Reducing the value of $k_c$ to $1e6$ yields
![type:audio](./media/rattle/sample_linear_1e6.wav)

## Zero-length cubic rattle

``` Cpp
connection.lowerBound = -0.f;
connection.higherBound = 0.f;
rattle.set_alphac(3);
```

| $k_c$\\ $Amp$ | <div style="width:260px">0.1</div>                          | <div style="width:260px">1</div>                           |
| ------------- | ----------------------------------------------------------- | ---------------------------------------------------------- |
| 1e6           | ![type:audio](./media/rattle/sample_zero_length_1e6_01.wav) | ![type:audio](./media/rattle/sample_zero_length_1e6_1.wav) |
| 1e8           | ![type:audio](./media/rattle/sample_zero_length_1e8_01.wav) | ![type:audio](./media/rattle/sample_zero_length_1e8_1.wav) |

## Symmetric cubic rattle

``` Cpp
connection.lowerBound = -0.5f;
connection.higherBound = 0.5f;
rattle.set_alphac(3);
```

| $k_c$\\ $mass$ | <div style="width:260px">1</div>                         | <div style="width:260px">1e4</div>                         |
| -------------- | -------------------------------------------------------- | ---------------------------------------------------------- |
| 1e6            | ![type:audio](./media/rattle/sample_symmetric_1e6_1.wav) | ![type:audio](./media/rattle/sample_symmetric_1e6_1e4.wav) |
| 1e8            | ![type:audio](./media/rattle/sample_symmetric_1e8_1.wav) | ![type:audio](./media/rattle/sample_symmetric_1e8_1e4.wav) |

<!-- This version is used for collisions in \cite{bilbao2014numerical}, in \cite{bilbao2019large}, \cite{bilbao2014}.

\pagebibliography -->
