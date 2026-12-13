# CBE162-Higher-Order-Systems-InternalMode-ForwardControl-FrequencyResponse-BodeDiagram

- **Internal Model Controller**, perfect rejection of the disturbance for closed loop , **gain of controller** to guaranteen stable closed loop function 
- **Proportional-Integral-Derivative Controller for closed loop**
- **Direct Synthesis** approach to design full feedback loop controller, avoid right half plane zero in process transfer function by choosing correct **2nd-order closed-loop response transfer function** cause it can lead to RHP pole non-stable controller 
- **second / higher order process transfer function**, can exhibit inverse response or overshoot, and oscillation

## Problem 5: Frequency Response and Bode Stability Criterion

<img width="590" height="260" alt="Screenshot 2026-12-13 at 12 19 37 AM" src="https://github.com/user-attachments/assets/2ac692ca-4209-4c71-9c2e-ba3f9fd1ee3d" />


Consider the process transfer function

$$
G_p(s)=\frac{6(s+1)e^{-2s}}{(4s+1)(2s+1)}.
$$

The rational part of the model is second order, with two LHP poles, one LHP zero, a steady-state gain of 6, and a time delay of 2 seconds.

$$
G_p(s)=\frac{6(s+1)e^{-2s}}{8s^2+6s+1}
$$

## Question 5(a) — Amplitude ratio and phase angle

### 1. Basic definitions of frequency response

For a stable linear time-invariant system subjected to a sinusoidal input, the steady-state output oscillates at the same frequency but may have a different amplitude and phase.

$$
x(t)=A\sin(\omega t)
$$

$$
y_{ss}(t)=\hat{A}\sin(\omega t+\phi)
$$

The amplitude ratio (AR) is the output amplitude divided by the input amplitude. The phase angle describes the time shift between the input and output.

$$
AR=\frac{\hat{A}}{A}
$$

$$
\phi=-\omega\Delta t=-\frac{2\pi\Delta t}{P},
\qquad \omega=\frac{2\pi}{P}
$$

Here, P is one complete period and a positive time delay corresponds to a negative phase angle.

To analyze the sinusoidal steady-state response, substitute the imaginary-axis frequency into the transfer function:

$$
s=j\omega,\qquad j^2=-1
$$

$$
AR=|G_p(j\omega)|,
\qquad \phi=\angle G_p(j\omega)
$$

### 2. Evaluate the process transfer function

$$
G_p(j\omega)=\frac{6(1+j\omega)e^{-2j\omega}}{(1+4j\omega)(1+2j\omega)}
$$

For a complex number in rectangular and polar forms,

$$
z=a+jb=re^{j\phi}
$$

$$
r=|z|=\sqrt{a^2+b^2},
\qquad \phi=\operatorname{atan2}(b,a)
$$

Multiplication of complex numbers multiplies their magnitudes and adds their phases. Division divides magnitudes and subtracts phases.

#### Component 1 — Constant gain

$$
AR_1=|6+j0|=6
$$

$$
\phi_1=0
$$

The positive gain amplifies the signal without introducing a phase shift.

#### Component 2 — LHP zero

$$
z=1+j\omega
$$

$$
AR_2=\sqrt{1+\omega^2}
$$

$$
\phi_2=\tan^{-1}(\omega)
$$

The LHP zero contributes phase lead.

#### Component 3 — First-order lag (time constant = 4 s)

$$
G_3(j\omega)=\frac{1}{1+4j\omega}
$$

$$
AR_3=\frac{1}{\sqrt{1+16\omega^2}}
$$

$$
\phi_3=-\tan^{-1}(4\omega)
$$

The reciprocal introduces attenuation and phase lag.

#### Component 4 — First-order lag (time constant = 2 s)

$$
G_4(j\omega)=\frac{1}{1+2j\omega}
$$

$$
AR_4=\frac{1}{\sqrt{1+4\omega^2}}
$$

$$
\phi_4=-\tan^{-1}(2\omega)
$$

#### Component 5 — Pure time delay

Using Euler's formula,

$$
e^{j\theta}=\cos(\theta)+j\sin(\theta)
$$

$$
e^{-2j\omega}=\cos(-2\omega)+j\sin(-2\omega)
=\cos(2\omega)-j\sin(2\omega)
$$

<img width="590" height="355" alt="Screenshot 2026-12-13 at 12 20 03 AM" src="https://github.com/user-attachments/assets/dffd9d94-cf8d-401f-9610-1f7caef64912" />


Cosine is even and sine is odd. Therefore,

$$
AR_5=\sqrt{\cos^2(2\omega)+\sin^2(2\omega)}=1
$$

The phase follows directly from the polar representation:

$$
\phi_5=-2\omega
$$

A pure time delay changes phase but does not change amplitude.

### 3. Final amplitude ratio and phase angle

Multiplying all component magnitudes,

$$
\boxed{AR_p(\omega)=\frac{6\sqrt{1+\omega^2}}{\sqrt{1+16\omega^2}\sqrt{1+4\omega^2}}}
$$

Adding the signed phase contributions,

$$
\boxed{\phi_p(\omega)=\tan^{-1}(\omega)-\tan^{-1}(4\omega)-\tan^{-1}(2\omega)-2\omega}
$$

The phase expression is in radians; multiply by 180 divided by pi to convert to degrees.

---

## Question 5(b) — Gain margin and maximum controller gain

### 1. What is gain margin (GM)?

**Gain margin is the factor by which the current positive controller gain can be multiplied to reach the relevant closed-loop stability boundary.** It measures relative stability: not merely whether the nominal system is stable, but how much gain increase it can tolerate.

For example, if

$$
GM=5,
$$

the gain can be multiplied by 5 to reach the critical gain. The system must remain below that value for strict stability in this example.

### 2. Why calculate gain margin at a phase angle of −180°?

For a unity negative-feedback system, the open-loop and closed-loop transfer functions are related as follows.

For unity negative feedback and a PI controller,

$$
G_c(s)=K_c\left(1+\frac{1}{\tau_I s}\right)
$$

$$
G_{OL}(s)=G_c(s)G_p(s)
$$

$$
G_{CL}(s)=\frac{G_{OL}(s)}{1+G_{OL}(s)}
$$

The closed-loop characteristic equation is

$$
1+G_{OL}(s)=0.
$$

At an oscillatory stability boundary, a pair of closed-loop poles lies on the imaginary axis. Substituting the imaginary-axis frequency gives

$$
G_{OL}(j\omega)=-1=1e^{-j\pi}.
$$

Thus, the critical conditions are

$$
|G_{OL}(j\omega)|=1,
\qquad \angle G_{OL}(j\omega)=-180^\circ.
$$

At a phase lag of 180 degrees, the additional sign inversion at the negative-feedback junction can reinforce the returning oscillation. Its amplitude decays, remains constant, or grows depending on the loop magnitude at the relevant phase crossover.

### 3. What is a Bode diagram?

A Bode diagram represents the frequency response of a transfer function using two plots with a common logarithmic frequency axis.

| Plot | Vertical axis | Horizontal axis | Meaning |
| --- | --- | --- | --- |
| Magnitude (upper) | Amplitude ratio or dB | Angular frequency (rad/s) | Amplification / attenuation |
| Phase (lower) | Phase angle (degrees) | Angular frequency (rad/s) | Phase lead / lag |

The supplied diagram uses the actual amplitude ratio on a logarithmic scale, not decibels. The labels 10¹, 10⁰, 10⁻¹ and 10⁻² correspond to AR values of 10, 1, 0.1 and 0.01.

![Question 5(b) supplied open-loop Bode diagram](Q5-bode-diagram.png)

<img width="577" height="710" alt="Screenshot 2026-12-13 at 12 18 50 AM" src="https://github.com/user-attachments/assets/68562842-9497-41af-9b95-6e94efbb46b6" />


*Figure 1. Supplied open-loop Bode diagram for Question 5(b), with nominal controller gain 1.*

### 4. Read the phase crossover and amplitude ratio

1. Start at **−180 degrees** on the lower phase plot.
2. Find its intersection with the phase curve and read the corresponding frequency.
3. Move vertically upward to the magnitude curve at the same frequency.
4. Read the amplitude ratio from the upper plot.

From Figure 1,

$$
\angle G_{OL}(j\omega_{pc})=-180^\circ
$$

$$
\omega_{pc}\approx 0.6\ \text{rad/s}
$$

$$
|G_{OL}(j\omega_{pc})|\approx0.2.
$$

### 5. Derive the gain margin from the frequency-response definition

A complex-valued frequency response has rectangular and polar representations:

$$
G_{OL}(j\omega)=a+jb=r e^{j\phi}.
$$

By definition,

$$
r=|G_{OL}(j\omega)|=AR_{OL}(\omega),
\qquad
\phi=\angle G_{OL}(j\omega).
$$

Therefore,

$$
\boxed{G_{OL}(j\omega)=AR_{OL}(\omega)e^{j\phi(\omega)}}
$$

From the supplied Bode diagram, the phase crossover occurs at approximately 0.6 rad/s, where the amplitude ratio is 0.2 and the phase is −180 degrees (−pi radians). Substituting these values into the polar representation,

$$
G_{OL}(j0.6)=0.2e^{j(-\pi)}.
$$

Using Euler's formula,

$$
e^{j\theta}=\cos\theta+j\sin\theta
$$

$$
e^{-j\pi}=\cos(-\pi)+j\sin(-\pi)=-1+j0=-1.
$$

Hence,

$$
\boxed{G_{OL}(j0.6)=0.2e^{-j\pi}=-0.2}
$$

At an oscillatory stability boundary, the open-loop response must reach the critical point:

$$
G_{OL,\text{critical}}(j\omega_{pc})=-1.
$$

The gain margin is the multiplication factor required to move the current response to this point:

$$
GM\,G_{OL,\text{current}}(j\omega_{pc})
=G_{OL,\text{critical}}(j\omega_{pc})
$$

$$
GM\times(-0.2)=-1
$$

$$
\boxed{GM=\frac{-1}{-0.2}=\frac{1}{0.2}=5}
$$

More generally, at the phase crossover frequency,

$$
GM\,AR_{OL}(\omega_{pc})e^{-j\pi}=-1
$$

$$
-GM\,AR_{OL}(\omega_{pc})=-1
$$

$$
\boxed{GM=\frac{1}{AR_{OL}(\omega_{pc})}}
$$

**Geometrical meaning:** The current complex value is −0.2 on the negative real axis. The critical point is −1. Multiplying by a positive gain changes the distance from the origin without changing the direction (phase remains −180 degrees). A factor of 5 moves the point from −0.2 to −1.

The corresponding gain margin in decibels is

$$
GM_{\text{dB}}=20\log_{10}(5)\approx13.98\ \text{dB}.
$$

### 6. Why does increasing controller gain increase AR?

For the PI controller,

$$
G_c(s)=K_c\left(1+\frac{1}{\tau_I s}\right).
$$

The open-loop frequency response is

$$
G_{OL}(j\omega)=K_c\left(1+\frac{1}{j\omega\tau_I}\right)G_p(j\omega).
$$

Holding the integral time fixed and multiplying the positive controller gain by a factor of alpha gives

$$
K_{c,\text{new}}=\alpha K_{c,\text{current}},\qquad \alpha>0
$$

$$
G_{OL,\text{new}}(j\omega)=\alpha G_{OL,\text{current}}(j\omega).
$$

By the magnitude and phase rules for complex multiplication,

$$
AR_{OL,\text{new}}(\omega)=\alpha AR_{OL,\text{current}}(\omega)
$$

$$
\phi_{OL,\text{new}}(\omega)=\phi_{OL,\text{current}}(\omega).
$$

The phase crossover frequency therefore remains the same, while the magnitude curve shifts upward when the positive gain increases.

Based on the supplied plot with nominal gain 1, the AR at the phase crossover is 0.2 times the new controller gain.

| Controller gain | AR at phase crossover | Expected closed-loop condition |
| ---: | ---: | --- |
| 1 | 0.2 | Stable |
| 2 | 0.4 | Stable |
| 3 | 0.6 | Stable |
| 4 | 0.8 | Stable |
| 5 | 1.0 | Marginally stable |
| 6 | 1.2 | Unstable |

These are the expected conditions under the standard Bode stability criterion, assuming nominal closed-loop stability and that the reported crossover is the relevant destabilizing one.

### 7. Gain margin versus percentage increase

The two quantities are different: gain margin is a multiplication factor, whereas the percentage increase measures the additional gain relative to the original value.

**Gain margin:**

$$
GM=\frac{K_{c,\text{critical}}}{K_{c,\text{current}}}=\frac{5}{1}=5
$$

**Critical controller gain:**

$$
K_{c,\text{critical}}=GM\,K_{c,\text{current}}=5\times1=5
$$

**Percentage increase:**

$$
\frac{K_{c,\text{critical}}-K_{c,\text{current}}}
{K_{c,\text{current}}}\times100\%
$$

$$
\boxed{\frac{5-1}{1}\times100\%=400\%}
$$

**Answer:** Based on the supplied Bode diagram, the controller gain can be increased by approximately 400% to reach the stability boundary. A strict stability requirement means staying below that critical gain.

### 8. General formulas to remember

$$
\boxed{GM=\frac{1}{AR_{OL}(\omega_{pc})}}
$$

$$
\boxed{K_{c,\text{critical}}=GM\,K_{c,\text{current}}}
$$

$$
\boxed{\text{Percentage increase}=(GM-1)\times100\%}
$$

**Physical meaning:** Gain margin represents the remaining allowance for increasing the controller gain before negative feedback can no longer suppress oscillations at the critical frequency.

### 9. Bode stability criterion — lecture example

The lecture example illustrates why a gain change shifts the magnitude plot while retaining the same phase curve.

![Lecture example of Bode stability criterion for three controller gains](bode-stability-example.png)

*Figure 2. Supplied lecture example of stable, marginally stable, and unstable cases.*

$$
G_{OL}(s)=\frac{2K_c}{(0.5s+1)^3}
$$

$$
AR_{OL}=\frac{2K_c}{(1+0.25\omega^2)^{3/2}}
$$

$$
\phi_{OL}=-3\tan^{-1}(0.5\omega)
$$

Solving for the phase crossover,

$$
-3\tan^{-1}(0.5\omega_{pc})=-180^\circ
$$

$$
\omega_{pc}=2\tan(60^\circ)=2\sqrt{3}\approx3.464\ \text{rad/min}
$$

The amplitude ratio at the crossover simplifies to

$$
AR_{OL}(\omega_{pc})=\frac{2K_c}{4^{3/2}}=\frac{K_c}{4}.
$$

| Controller gain | AR at phase crossover | Closed-loop stability for this example |
| ---: | ---: | --- |
| 1 | 0.25 | Stable |
| 4 | 1 | Marginally stable |
| 20 | 5 | Unstable |

<img width="593" height="332" alt="Screenshot 2026-12-13 at 12 19 08 AM" src="https://github.com/user-attachments/assets/1092257c-7964-4030-b543-ddbbfd3ca068" />


### 10. Gain margin versus phase margin

| | Gain margin (GM) | Phase margin (PM) |
| --- | --- | --- |
| Begin at | Phase = −180° | AR = 1 (0 dB) |
| Reading direction | Lower plot to upper plot | Upper plot to lower plot |
| Meaning | Allowable gain multiplication factor | Additional phase lag tolerated |

$$
GM=\frac{1}{|G_{OL}(j\omega_{pc})|}
$$

$$
PM=180^\circ+\angle G_{OL}(j\omega_{gc}),
\qquad |G_{OL}(j\omega_{gc})|=1
$$

These simple Bode stability comparisons apply under the usual conditions for the examples; systems with unstable open-loop poles or multiple relevant crossovers require a full Nyquist stability assessment.

### Consistency note

The numerical answer in Question 5(b) follows the supplied Bode diagram and answer sheet. However, evaluating the stated process at the reported phase crossover gives

$$
|G_p(j0.6)|=\frac{6\sqrt{1+0.6^2}}{\sqrt{1+16(0.6)^2}\sqrt{1+4(0.6)^2}}\approx1.723.
$$

A standard PI controller with positive integral time and nominal gain 1 has

$$
|G_c(j\omega)|=\sqrt{1+\frac{1}{(\tau_I\omega)^2}}\geq1.
$$

Consequently the stated process and standard PI controller cannot produce the plotted open-loop magnitude of 0.2 at 0.6 rad/s unless additional dynamics or scaling are present. For Question 5(b), use the provided plot as instructed; the 400% result is a plot-based answer, not an independently verified result from the stated model.

