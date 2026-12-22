---
icon: simple/markdown
---

# Single linear string

The string model is a simple one, considering transverse vibrations only, fixed-fixed boundary condition, inharmonicity effect and a 2 parameter loss model (more loss at high frequency).

## Writing with physical parameters

The physical parameters relevant to the model writing are those in the following table.

| Symbol               | Description                    |
| -------------------- | ------------------------------ |
| $\rho$               | Density                        |
| $A$                  | Cross-section area             |
| $\mu = \rho A$       | Linear mass density            |
| $T$                  | Tension                        |
| $E$                  | Young's modulus                |
| $I= \frac{A}{4 \pi}$ | Moment of Inertia              |
| $\eta_0$             | First dissipation coefficient  |
| $\eta_1$             | Second dissipation coefficient |
| $l_0$                | Length                         |

Using these parameters, the dynamics of the transverse displacement $u$ writes as

$$
\begin{equation}
\left(\mu \partial_t^2 - T \partial_x^2 + EI \partial_x^4 \right) u = -2 \mu (\eta_0 - \eta_1 \partial_x^2) \partial_t u + f_{\rm ext},
\end{equation}
$$

with $f_{\rm ext}$ a distributed linear force density. The dynamics fulfill the power balance

$$
\begin{equation}
\frac{\rm d}{\rm dt} H + P_{\rm diss} + P_{\rm ext} =  0,
\end{equation}
$$

with

$$
\begin{align*}
& H = \frac{1}{2} \left(\vert\vert \partial_x u \vert\vert^2_T + \vert\vert \partial_x^2 u \vert\vert^2_{EI} + \vert\vert \partial_t u \vert\vert^2_{\mu}\right), \\
& P_{\rm diss} = - 2 \mu \left( \vert\vert \partial_t u \vert\vert^2_{\eta_0} + \vert\vert \partial_x \partial_t u \vert\vert^2_{\eta_1}\right),                  \\
& P_{\rm ext} = <\partial_t u, f_{\rm ext}>.
\end{align*}
$$

## Dimensionless writing

The parameter set can be reduced to the following table, considering that the string is of unit length (dimensionless spatial coordinates).

| Symbol   | Description                    | Value                                                   |
| -------- | ------------------------------ | ------------------------------------------------------- |
| $f_0$    | Fundamental frequency          | $\frac{1}{2 L_0} \sqrt{\frac{T}{\mu}} \sqrt{1 + \beta}$ |
| $\beta$  | Inharmonicity level            | $\frac{\pi^2 EI}{Tl_0^2}$                               |
| $G$      | Input force gain               | $\frac{1}{\mu}$                                         |
| $\eta_0$ | First dissipation coefficient  | $\eta_0$                                                |
| $\eta_1$ | Second dissipation coefficient | $\eta_1$                                                |

The effective number of distinct parameters is thus $5$ per string. Assuming low losses, the series of eigenfrequencies is

$$f_n = \frac{(n+1) \sqrt{1 + \beta (n+1)^2}}{\sqrt{1 + \beta}} f_0.$$

With the reduced parameter set, the dynamics equation writes

$$
\begin{equation}
  \left(\partial_t^2 - \frac{4f_0^2}{1 + \beta} \partial_x^2 + \frac{4 f_0^2 \beta}{\pi^2(1 + \beta)} \partial_x^4 \right) u = -2 (\eta_0 - \eta_1 \partial_x^2) \partial_t u + G f_{\rm ext},
\end{equation}
$$

and the energy (integrated on the dimensionless domain)

$$H = \frac{1}{2} \left(\vert\vert \partial_x u \vert\vert^2_{ \frac{4f_0^2}{1 + \beta}} + \vert\vert \partial_x^2 u \vert\vert^2_{\frac{4 f_0^2 \beta}{\pi^2 (1 + \beta)}} + \vert\vert \partial_t u \vert\vert^2 \right).$$

## Equivalent decay time

From a study in the Fourier domain, one can show that the system follows an exponential decay of form $A(t, \omega) = A_0 e^{-\eta(\omega) t}$ with

$$
  \eta(\omega) = \eta_0 + \eta_1 \zeta(\omega), \quad \zeta(\omega) = \frac{\pi^2}{2 \beta} \left(-1 + \sqrt{1 + \frac{\beta(1 + \beta)}{\pi^2 f_0^2} \omega^2}\right).
$$

The equivalent decay time can be written as function of frequency as

$$T_{60} (\omega) = \frac{3 {\rm ln}(10)}{\eta(\omega)} \approx \frac{6.9}{\eta(\omega)}.$$

The equivalent decay time at $0$ Hz is dependent only on the value of $\eta_0$, as $T_{60} (0) = \frac{6.9}{\eta_0}$. To build a second "brightness" type control parameter $\gamma$, "orthogonal" to $T_{60} (0)$, the following definition is proposed,

$$\gamma = \frac{1}{1 + \left(\frac{1}{T_{60} (1000)} - \frac{1}{T_{60} (0)}\right)} = \frac{1}{1 + \frac{\eta_1 \zeta(\omega_c)}{6.9}},$$

where $\omega_c$ is a chosen characteristic pulsation. Inverting the relation gives the value of $\eta_1$ as a function of $\gamma$:

$$\eta_1 = \left(\frac{1}{\gamma} - 1\right) \frac{6.9}{\zeta(\omega_c)}.$$

=== "Linear $\gamma$ scaling"

    | $f_0$\\ $\gamma$ | <div style="width:180px">0.1</div>                          | <div style="width:180px">0.2</div>                          | <div style="width:180px">0.3</div>                          | <div style="width:180px">0.4</div>                          | <div style="width:180px">0.5</div>                          | <div style="width:180px">0.6</div>                          | <div style="width:180px">0.7</div>                          | <div style="width:180px">0.8</div>                          | <div style="width:180px">0.9</div>                          | <div style="width:180px">1</div>                            |
    | ---------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
    | 80 Hz            | ![type:audio](./media/dampingTest/sample_80.00Hz0.10.wav)   | ![type:audio](./media/dampingTest/sample_80.00Hz0.20.wav)   | ![type:audio](./media/dampingTest/sample_80.00Hz0.30.wav)   | ![type:audio](./media/dampingTest/sample_80.00Hz0.40.wav)   | ![type:audio](./media/dampingTest/sample_80.00Hz0.50.wav)   | ![type:audio](./media/dampingTest/sample_80.00Hz0.60.wav)   | ![type:audio](./media/dampingTest/sample_80.00Hz0.70.wav)   | ![type:audio](./media/dampingTest/sample_80.00Hz0.80.wav)   | ![type:audio](./media/dampingTest/sample_80.00Hz0.90.wav)   | ![type:audio](./media/dampingTest/sample_80.00Hz1.00.wav)   |
    | 440 Hz           | ![type:audio](./media/dampingTest/sample_440.00Hz0.10.wav)  | ![type:audio](./media/dampingTest/sample_440.00Hz0.20.wav)  | ![type:audio](./media/dampingTest/sample_440.00Hz0.30.wav)  | ![type:audio](./media/dampingTest/sample_440.00Hz0.40.wav)  | ![type:audio](./media/dampingTest/sample_440.00Hz0.50.wav)  | ![type:audio](./media/dampingTest/sample_440.00Hz0.60.wav)  | ![type:audio](./media/dampingTest/sample_440.00Hz0.70.wav)  | ![type:audio](./media/dampingTest/sample_440.00Hz0.80.wav)  | ![type:audio](./media/dampingTest/sample_440.00Hz0.90.wav)  | ![type:audio](./media/dampingTest/sample_440.00Hz1.00.wav)  |
    | 1000 Hz          | ![type:audio](./media/dampingTest/sample_1000.00Hz0.10.wav) | ![type:audio](./media/dampingTest/sample_1000.00Hz0.20.wav) | ![type:audio](./media/dampingTest/sample_1000.00Hz0.30.wav) | ![type:audio](./media/dampingTest/sample_1000.00Hz0.40.wav) | ![type:audio](./media/dampingTest/sample_1000.00Hz0.50.wav) | ![type:audio](./media/dampingTest/sample_1000.00Hz0.60.wav) | ![type:audio](./media/dampingTest/sample_1000.00Hz0.70.wav) | ![type:audio](./media/dampingTest/sample_1000.00Hz0.80.wav) | ![type:audio](./media/dampingTest/sample_1000.00Hz0.90.wav) | ![type:audio](./media/dampingTest/sample_1000.00Hz1.00.wav) |

=== "Square root $\gamma$ scaling"

    | $f_0$\\ $\gamma^2$ | <div style="width:180px">0.1</div>                                    | <div style="width:180px">0.2</div>                                    | <div style="width:180px">0.3</div>                                    | <div style="width:180px">0.4</div>                                    | <div style="width:180px">0.5</div>                                    | <div style="width:180px">0.6</div>                                    | <div style="width:180px">0.7</div>                                    | <div style="width:180px">0.8</div>                                    | <div style="width:180px">0.9</div>                                    | <div style="width:180px">1</div>                                      |
    | ------------------ | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
    | 80 Hz              | ![type:audio](./media/dampingTestSquareRoot/sample_80.00Hz0.10.wav)   | ![type:audio](./media/dampingTestSquareRoot/sample_80.00Hz0.20.wav)   | ![type:audio](./media/dampingTestSquareRoot/sample_80.00Hz0.30.wav)   | ![type:audio](./media/dampingTestSquareRoot/sample_80.00Hz0.40.wav)   | ![type:audio](./media/dampingTestSquareRoot/sample_80.00Hz0.50.wav)   | ![type:audio](./media/dampingTestSquareRoot/sample_80.00Hz0.60.wav)   | ![type:audio](./media/dampingTestSquareRoot/sample_80.00Hz0.70.wav)   | ![type:audio](./media/dampingTestSquareRoot/sample_80.00Hz0.80.wav)   | ![type:audio](./media/dampingTestSquareRoot/sample_80.00Hz0.90.wav)   | ![type:audio](./media/dampingTestSquareRoot/sample_80.00Hz1.00.wav)   |
    | 440 Hz             | ![type:audio](./media/dampingTestSquareRoot/sample_440.00Hz0.10.wav)  | ![type:audio](./media/dampingTestSquareRoot/sample_440.00Hz0.20.wav)  | ![type:audio](./media/dampingTestSquareRoot/sample_440.00Hz0.30.wav)  | ![type:audio](./media/dampingTestSquareRoot/sample_440.00Hz0.40.wav)  | ![type:audio](./media/dampingTestSquareRoot/sample_440.00Hz0.50.wav)  | ![type:audio](./media/dampingTestSquareRoot/sample_440.00Hz0.60.wav)  | ![type:audio](./media/dampingTestSquareRoot/sample_440.00Hz0.70.wav)  | ![type:audio](./media/dampingTestSquareRoot/sample_440.00Hz0.80.wav)  | ![type:audio](./media/dampingTestSquareRoot/sample_440.00Hz0.90.wav)  | ![type:audio](./media/dampingTestSquareRoot/sample_440.00Hz1.00.wav)  |
    | 1000 Hz            | ![type:audio](./media/dampingTestSquareRoot/sample_1000.00Hz0.10.wav) | ![type:audio](./media/dampingTestSquareRoot/sample_1000.00Hz0.20.wav) | ![type:audio](./media/dampingTestSquareRoot/sample_1000.00Hz0.30.wav) | ![type:audio](./media/dampingTestSquareRoot/sample_1000.00Hz0.40.wav) | ![type:audio](./media/dampingTestSquareRoot/sample_1000.00Hz0.50.wav) | ![type:audio](./media/dampingTestSquareRoot/sample_1000.00Hz0.60.wav) | ![type:audio](./media/dampingTestSquareRoot/sample_1000.00Hz0.70.wav) | ![type:audio](./media/dampingTestSquareRoot/sample_1000.00Hz0.80.wav) | ![type:audio](./media/dampingTestSquareRoot/sample_1000.00Hz0.90.wav) | ![type:audio](./media/dampingTestSquareRoot/sample_1000.00Hz1.00.wav) |

=== "Log $\gamma$ scaling"

    | $f_0$\\ $\frac{(10^{\gamma -1} - 0.1)}{0.9}$ | <div style="width:180px">0.1</div>                             | <div style="width:180px">0.2</div>                             | <div style="width:180px">0.3</div>                             | <div style="width:180px">0.4</div>                             | <div style="width:180px">0.5</div>                             | <div style="width:180px">0.6</div>                             | <div style="width:180px">0.7</div>                             | <div style="width:180px">0.8</div>                             | <div style="width:180px">0.9</div>                             | <div style="width:180px">1</div>                               |
    | -------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- |
    | 80 Hz                                        | ![type:audio](./media/dampingTestLog/sample_80.00Hz0.10.wav)   | ![type:audio](./media/dampingTestLog/sample_80.00Hz0.20.wav)   | ![type:audio](./media/dampingTestLog/sample_80.00Hz0.30.wav)   | ![type:audio](./media/dampingTestLog/sample_80.00Hz0.40.wav)   | ![type:audio](./media/dampingTestLog/sample_80.00Hz0.50.wav)   | ![type:audio](./media/dampingTestLog/sample_80.00Hz0.60.wav)   | ![type:audio](./media/dampingTestLog/sample_80.00Hz0.70.wav)   | ![type:audio](./media/dampingTestLog/sample_80.00Hz0.80.wav)   | ![type:audio](./media/dampingTestLog/sample_80.00Hz0.90.wav)   | ![type:audio](./media/dampingTestLog/sample_80.00Hz1.00.wav)   |
    | 440 Hz                                       | ![type:audio](./media/dampingTestLog/sample_440.00Hz0.10.wav)  | ![type:audio](./media/dampingTestLog/sample_440.00Hz0.20.wav)  | ![type:audio](./media/dampingTestLog/sample_440.00Hz0.30.wav)  | ![type:audio](./media/dampingTestLog/sample_440.00Hz0.40.wav)  | ![type:audio](./media/dampingTestLog/sample_440.00Hz0.50.wav)  | ![type:audio](./media/dampingTestLog/sample_440.00Hz0.60.wav)  | ![type:audio](./media/dampingTestLog/sample_440.00Hz0.70.wav)  | ![type:audio](./media/dampingTestLog/sample_440.00Hz0.80.wav)  | ![type:audio](./media/dampingTestLog/sample_440.00Hz0.90.wav)  | ![type:audio](./media/dampingTestLog/sample_440.00Hz1.00.wav)  |
    | 1000 Hz                                      | ![type:audio](./media/dampingTestLog/sample_1000.00Hz0.10.wav) | ![type:audio](./media/dampingTestLog/sample_1000.00Hz0.20.wav) | ![type:audio](./media/dampingTestLog/sample_1000.00Hz0.30.wav) | ![type:audio](./media/dampingTestLog/sample_1000.00Hz0.40.wav) | ![type:audio](./media/dampingTestLog/sample_1000.00Hz0.50.wav) | ![type:audio](./media/dampingTestLog/sample_1000.00Hz0.60.wav) | ![type:audio](./media/dampingTestLog/sample_1000.00Hz0.70.wav) | ![type:audio](./media/dampingTestLog/sample_1000.00Hz0.80.wav) | ![type:audio](./media/dampingTestLog/sample_1000.00Hz0.90.wav) | ![type:audio](./media/dampingTestLog/sample_1000.00Hz1.00.wav) |

Log scaling seems to be the best option to get a rather linear feeling on modulations of $\beta$.

## Transfer function

### Modal decomposition

After diagonalizing, the system reduces to a bank of modes. The force-displacement transfer function then corresponds to a bank of second order lowpass filters

$$H_i (\omega) = A_i \frac{1}{-\omega^2 + i \frac{\omega_i}{Q_i} + \omega_i^2},$$

with $\omega_i$ pulsations corresponding to the harmonic series, and $Q_i = \frac{\omega_i}{2 \eta(\omega_i)} = \frac{\pi f_i}{\eta(\omega_i)}$.

The magnitude may be written as

$$
\begin{equation}
{\rm abs} (H_i(\omega)) = \frac{A_i}{\sqrt{\left(\omega_0^2 - \omega^2\right)^2 + \left(\frac{\omega_0\omega}{Q_0}\right)^2}}.
\end{equation}
$$

The maximum amplitude appears at resonance $\omega = \omega_i$ and is

$$
  {\rm abs} (H_i(\omega_i)) = \frac{A_i Q_i}{\omega_i^2}.
$$

### Resonator use case (sustained excitation close to mode frequencies)

The above has been written for a single mode. If modes are excited well below their characteristic pulsation, the gain tends toward the DC gain $\frac{A_i}{\omega_i^2}$. For high quality factors, the DC gain is negligible in front of the gain at resonance.
Also, from our model, $Q \propto \omega$ (in the "brightest" scenario, $\eta_1 = 0$) and ${\rm abs}(H_i(\omega_i)) \propto \frac{1}{\omega_i}$. The amplitude of $A_i$ mainly depends on the spatial extent of the excitation force. For point-wise excitation and listening positions, $A_i$ is equal to the product of the evaluation of the corresponding modal shapes at excitation and listening positions. This quantity is upper bounded by $1$.

From the previous consideration, and under a sustained excitation of amplitude $1$ close to the resonances of the system, the output displacement can be normalized using the quantity

$$
  \overline{A_0} = \frac{\omega_0^2}{Q_0}.
$$

This type of normalization works in resonator use cases. However, for short impulse excitations, it results in too small output levels.

### Impulse driven use case

For impulse excitations of short duration (when compared to the decay time), the following approach can be used. Rewriting the transfer function for a single mode
as an equivalent 1 d.o.f. dynamical system gives

$$
\begin{equation}
  \ddot q_i + \frac{\omega_i}{Q_i}\dot q_i + \omega_i^2 q_i = A_i u(t),
\end{equation}
$$

for which the unit impulse response is

$$
\begin{equation}
  h(t) =
  \begin{cases}
  \frac{A_i}{\omega_d} e^{-\frac{\omega_i t}{2 Q_i}} sin (\omega_d t) & \text{if $t>0$}, \\
  0 & \text{otherwise}, \\
  \end{cases}
\end{equation}
$$

where $\omega_d = \omega_i \sqrt{1 - \frac{1}{4 Q_i^2}}$ is the damping modified angular frequency. Under the assumption that $Q\gg 1$, then $\omega_d \approx \omega_i$ (which is used in the following).
Then for any input signal $u(t)$, the displacement can be expressed by the convolution

$$
 q(t) = \int_0^t u(\tau) h(t - \tau) d\tau.
$$

For an impulse of duration $T$, the displacement for $t> T$ is approximated as (by neglecting the amplitude decay during the impulse, motivated by $Q\gg 1$)

$$
\begin{align}
  q(t) &= A_i \int_0^T u(\tau) \frac{1}{\omega_d} e^{-\frac{\omega_i (t- \tau)}{2 Q_i}} sin (\omega_d t) d\tau, \\
  &= \frac{A_i}{\omega_d} \int_0^T u(\tau) e^{-\frac{\omega_i (t-\tau)}{2 Q_i}} e^{i (\omega_d (t-\tau) + \frac{\pi}{2})} d\tau, \\
  &\approx \frac{A_i}{\omega_i}  e^{i (\omega_i t + \frac{\pi}{2})} \int_0^T u(\tau) e^{- i \omega_i \tau} d\tau \; e^{-\frac{\omega_i (t)}{2 Q_i}}.
\end{align}
$$

For $t> T$, $q$ is thus a decaying sinusoid with initial amplitude

$$ \frac{A_i}{\omega_i}  \int_0^T u(\tau) e^{- i \omega_i \tau} d\tau = \frac{A_i \vert U(\omega_i) \vert}{\omega_i},$$

with $\vert U(\omega_i) \vert$ the Fourier transform of the input impulse at the resonance frequency of the system.

### Fourier transform of the struck-like impulse

A (normalized) struck-like force impulse of duration $T$ writes

$$
\begin{equation}
  u(t) =
  \begin{cases}
  1 - cos\left(2 \pi \frac{t}{T}\right) & \text{if $0<t<T$}, \\
  0 & \text{otherwise}. \\
  \end{cases}
\end{equation}
$$

The fourier transform of the pulse at a frequency $\omega_0$ writes

$$
\begin{align*}
  U(\omega_0) &= \int_0^T \left(1 - cos\left(2 \pi \frac{t}{T}\right)\right) e^{- i \omega_0 \tau} d\tau, \\
  &= \frac{1 - e^{-i\omega_0 T}}{i}\left(\frac{1}{\omega_0} - \frac{1}{2 \left(\omega_0 -\frac{2 \pi}{T}\right)} - \frac{1}{2 \left(\omega_0 + \frac{2 \pi}{T}\right)}  \right), \\
  & = \frac{1 - e^{-i\omega_0 T}}{i} \left(\frac{1}{\omega_0} - \frac{\omega_0}{ \omega_0^2 - \left(\frac{2 \pi}{T}\right)^2} \right), \\
  & = \frac{1 - e^{-i\omega_0 T}}{i} \left(\frac{ - \left(\frac{2 \pi}{T}\right)^2}{ \omega_0 \left(\omega_0^2 - \left(\frac{2 \pi}{T}\right)^2\right)} \right),\\
  & = (1 - e^{-i\omega_0 T}) \left(\frac{ i \left(\frac{2 \pi}{T}\right)^2}{ \omega_0 \left(\omega_0^2 - \left(\frac{2 \pi}{T}\right)^2\right)} \right).
\end{align*}
$$

Noticing

$$
\begin{align}
  1 - e^{-i \omega_0 T} &= 1 - {\rm cos}(\omega_0 T) + i {\rm sin} (\omega_0 T), \\
 &= 2 {\rm sin}(0.5 \omega_0 T)^2 + i {\rm sin} (\omega_0 T), \\
 &= 2 {\rm sin}(0.5 \omega_0 T)^2 + 2 i {\rm sin} (0.5 \omega_0 T) {\rm cos}( 0.5 \omega_0 T), \\
 &= 2 i {\rm sin}(0.5 \omega_0 T) ({\rm cos}( 0.5 \omega_0 T) - i {\rm sin}(0.5 \omega_0 T)), \\
 &= 2 i {\rm sin}(0.5 \omega_0 T) e^{-0.5 i \omega_0 T},
\end{align}
$$

the absolute value can be written as

$$
  \vert U(\omega_0)\vert = 2 \vert{\rm sin}(0.5 \omega_0 T)\vert \left(\frac{ \left(\frac{2 \pi}{T}\right)^2}{ \omega_0 \vert \omega_0^2 - \left(\frac{2 \pi}{T}\right)^2\vert} \right).
$$

Assuming a short impulse, $\omega_0 T \ll 2 \pi$, the expression of the absolute value simplifies to

$$
  \vert U(\omega_0)\vert = T .
$$

### Normalization modes in the code

The above has been added to the code under the form of two different normalization modes, selectable for a single string.

``` Cpp title="StringProcessorLinear.h"
enum struct NormalizationMode
{
  Off,
  Resonator, // For long tone close to resonance frequency. Can still saturate if every mode is excited in phase for long.
  Impulse,   // For short impulses of carateristic duration T.
  enum_count
};
```

### Numerical testing

First, the amplitude of the displacement obtained from simulation and formulas are compared.
Excitation and observation points are colocated in the middle of the string.
A low value of $\beta = 1e-4$ is used, with $T_{60} = 15$s and $brightness = 0.8$ (before log scaling).
The impulse duration is set to $T = 1e-3$s.

<figure markdown="span">

![Image title](media/normalizationTest/NormalizationImpulse1.png){ width="500" }

<figcaption>Normalization test: output displacement amplitude as a function of fundamental frequency. </figcaption>

</figure>

Both the original formula and the first order approximation for low $\omega_0$ are far from the simulation result.
Even at low frequencies, the formulas are off by a factor of 2.
The main hypothesis for this error is that the above equation only considers the first mode, whereas the
code includes the whole series.

Considering the first order approximation for the first mode, an infinite sum of the predicted amplitude on all the mode yields
a geometrical suite (with an harmonic string):

$$
\sum_{i=0}^{\inf} \frac{T}{\omega_i} =
\sum_{i=0}^{\inf} \frac{T}{\omega_0} \left(\frac{1}{2}\right)^i=
\frac{T}{\omega_0} \frac{1}{1 - \frac{1}{2}}=
\frac{2T}{\omega_0}.
$$

The sum indeed makes appear a factor of 2 in front of the 1 mode only formula. However, looking at the previous figure reveals that
using the simplified formula quickly overestimates the gain as the frequency goes up. The sum using the second formula can be estimated numerically

<figure markdown="span">

![Image title](media/normalizationTest/NormalizationImpulse2.png){ width="500" }

<figcaption>Normalization test with mode summing: output displacement amplitude as a function of fundamental frequency. </figcaption>

</figure>

Both methods match well at low frequencies but quickly drift away. This is surprising as the derivation of the "complex" method
was, I thought, mostly made of overestimating assumptions.

## Numerical scheme

We use a standard FDTD scheme. It can be written (on the dimensionless equations) as

$$
\begin{equation}
A q^{n+1} = B q^n + C q^{n-1} + D f_{\rm ext}^n
\end{equation}
$$

with

$$
  A = \left(\frac{1}{dt^2} + \frac{\eta_0}{dt}\right) \mathbb{I}, \quad B = \frac{2 \mathbb I}{dt^2} + \frac{4f_0^2}{1+\beta} D^2 -  \frac{4f_0^2 \beta }{\pi^2 (1 + \beta)}D^4 + \frac{2 \eta_1}{dt} D^2 , \quad C = - \left(\frac{1}{dt^2} - \frac{\eta_0}{dt}\right) \mathbb{I} - \frac{2 \eta_1}{dt} D^2.
$$

From the above formula, $q^{+1}$ can be written as

$$
\begin{equation}
  q^{n+1} = q_{\rm int}^{n+1} + A^{-1} D f_{\rm ext}^n.
\end{equation}
$$

This writing is used in updates of point-wise nonlinear connections (with rattles).

### Power balance

The scheme preserves the discrete power-balance

$$
  \frac{E^{n+\frac{1}{2}} - E^{n-\frac{1}{2}}}{dt} = - \vert\vert \frac{q^{n+1} - q^{n-1}}{2dt} \vert\vert^2_{2 h \rho A (\eta_0 \mathbb I - \eta_1 D^2) } + \frac{q^{n+1} - q^{n-1}}{2dt}D f_{\rm ext}^n
$$

with pseudo-energy

$$
  E^{n+\frac{1}{2}} = \frac{1}{2} \left( \vert\vert \delta_{t+} q^n\vert\vert_{\widetilde M^{-1}} + \vert\vert \mu_{t+} q^n \vert\vert_K \right).
$$

If $f_{\rm ext}^n$ is of the form

$$
\begin{align}
f_{\rm ext}^n &= \frac{V(\mu_{t+} q^n) - V(\mu_{t+} q^{n-1})}{\mu_{t+} q^{n} - \mu_{t+} q^{n-1}},\\\
&= 2 \frac{V^{n+\frac{1}{2}} - V^{n - \frac{1}{2}}}{q^{n+1} - q^{n-1}},
\end{align}
$$

then the external forcing term can be rewritten as one arising from a nonlinear potential $V$:

$$
  \frac{q^{n+1} - q^{n-1}}{2dt}D f_{\rm ext}^n = \frac{V^{n+\frac{1}{2}} - V^{n - \frac{1}{2}}}{dt}.
$$
