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
evaluated at the connection point. These displacements are grouped in vector $q_{s}$.

Considering a common contact parameters $k_c$ and $\alpha_c$ for each boundaries of the rattle, the collision potential writes

$$
    E_c(q, q_s) = \frac{1}{\alpha_c + 1} \vert (q_s -q - h_{\rm top})_{>0} ^{\alpha_c+1} + (-q_s + q - h_{\rm bottom})_{>0} ^{\alpha_c+1} \vert,
$$

where exponentiation is meant element-wise and $>0$ subscripts is a shortcut for the heavyside function.

The force applied on the rattle and on each strings is

$$
    F_c(q, q_s) = \nabla E_c.
$$
