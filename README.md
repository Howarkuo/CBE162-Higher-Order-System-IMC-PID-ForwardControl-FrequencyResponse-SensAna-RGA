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

---

## Question 5(c) — Bonus: Phase margin and maximum additional time delay

**Question:** Based on the supplied open-loop Bode diagram in Figure 1, determine how much additional time delay can be accommodated before the closed-loop system becomes unstable.

### 1. What is phase margin (PM)?

Phase margin is the amount of additional phase lag that a nominally stable feedback system can tolerate at its gain crossover frequency before reaching the relevant oscillatory stability boundary.

Recall the closed-loop transfer function for unity negative feedback:

$$
G_{CL}(s)=\frac{G_{OL}(s)}{1+G_{OL}(s)}.
$$

At an oscillatory stability boundary,

$$
1+G_{OL}(j\omega)=0
$$

$$
G_{OL}(j\omega)=-1=1e^{-j\pi}.
$$

The two critical conditions are therefore

$$
\boxed{|G_{OL}(j\omega)|=1,\qquad \angle G_{OL}(j\omega)=-180^\circ}
$$

For gain margin in Question 5(b), we start with the phase of −180 degrees and determine how much gain is required to make AR equal to 1. For phase margin in Question 5(c), we start with AR equal to 1 and determine how much additional phase lag is needed to reach −180 degrees.

### 2. Read the gain crossover frequency from the Bode diagram

Use the same Bode diagram in Figure 1, but read it in the opposite direction to Question 5(b):

1. Start at AR = 1 (equivalent to 0 dB) on the upper magnitude plot.
2. Identify the intersection with the magnitude curve.
3. Read the corresponding gain crossover frequency.
4. Move vertically downward to the phase plot to find the phase angle at that frequency.

From the supplied diagram and solution,

$$
AR_{OL}(\omega_{gc})=1
$$

$$
\boxed{\omega_{gc}\approx0.17\ \text{rad/s}}
$$

$$
\boxed{\phi_{OL}(\omega_{gc})\approx-120^\circ}
$$

The gain crossover frequency is also denoted by omega_g in the answer sheet.

### 3. Derive the phase margin

Phase margin is the angular distance between the current phase and the critical phase of −180 degrees at the gain crossover frequency.

$$
PM=\phi_{OL}(\omega_{gc})-(-180^\circ)
$$

$$
\boxed{PM=180^\circ+\phi_{OL}(\omega_{gc})}
$$

Substitute the value from the phase plot:

$$
PM=180^\circ+(-120^\circ)
$$

$$
\boxed{PM=60^\circ}
$$

In radians,

$$
PM_{\text{rad}}=60^\circ\left(\frac{\pi}{180^\circ}\right)=\frac{\pi}{3}\ \text{rad}.
$$

The current loop has an amplitude ratio of 1 and a phase of −120 degrees. It can tolerate another 60 degrees of phase lag at this frequency before reaching −180 degrees.

### 4. Why does adding time delay decrease phase margin?

Let Delta theta denote an **additional** pure time delay in the feedback loop. Its transfer function is

$$
G_{\text{delay}}(s)=e^{-\Delta\theta s}.
$$

The new open-loop transfer function is

$$
G_{OL,\text{new}}(s)=G_{OL,\text{original}}(s)e^{-\Delta\theta s}.
$$

Substitute the sinusoidal frequency:

$$
G_{OL,\text{new}}(j\omega)
=G_{OL,\text{original}}(j\omega)e^{-j\omega\Delta\theta}.
$$

Using Euler's formula,

$$
e^{-j\omega\Delta\theta}
=\cos(\omega\Delta\theta)-j\sin(\omega\Delta\theta).
$$

Magnitude of the additional time delay:

$$
\left|e^{-j\omega\Delta\theta}\right|
=\sqrt{\cos^2(\omega\Delta\theta)+\sin^2(\omega\Delta\theta)}
=1.
$$

Phase angle of the additional time delay:

$$
\boxed{\phi_{\text{delay}}=-\omega\Delta\theta}
$$

Thus,

$$
AR_{OL,\text{new}}(\omega)=AR_{OL,\text{original}}(\omega)
$$

$$
\phi_{OL,\text{new}}(\omega)
=\phi_{OL,\text{original}}(\omega)-\omega\Delta\theta.
$$

Unlike a positive controller gain change, a pure time delay changes the phase without changing the magnitude. The gain crossover frequency remains unchanged because the magnitude plot is unchanged.

### 5. Derive the maximum additional time delay

This time the critical open-loop magnitude is already 1. At the gain crossover frequency, write the nominal complex frequency response in polar form:

$$
G_{OL,\text{original}}(j\omega_{gc})
=1e^{j\phi_{OL}(\omega_{gc})}.
$$

Adding a time delay gives

$$
G_{OL,\text{new}}(j\omega_{gc})
=e^{j[\phi_{OL}(\omega_{gc})-\omega_{gc}\Delta\theta]}.
$$

At the oscillatory stability boundary the new phase must reach −pi radians:

$$
\phi_{OL}(\omega_{gc})-\omega_{gc}\Delta\theta_{\max}=-\pi.
$$

Rearrange:

$$
\omega_{gc}\Delta\theta_{\max}
=\pi+\phi_{OL}(\omega_{gc})
=PM_{\text{rad}}.
$$

Therefore,

$$
\boxed{\Delta\theta_{\max}=\frac{PM_{\text{rad}}}{\omega_{gc}}}
$$

When the phase margin is expressed in degrees, convert it to radians before dividing:

$$
\boxed{\Delta\theta_{\max}
=\frac{PM_{\text{deg}}\pi}{180\omega_{gc}}
=\frac{PM_{\text{deg}}}{\omega_{gc}(180/\pi)}}
$$

### 6. Calculate the numerical result

Using the values obtained from the Bode diagram,

$$
\Delta\theta_{\max}=\frac{60(\pi/180)}{0.17}
$$

$$
=\frac{\pi/3}{0.17}=6.16\ \text{s}.
$$

$$
\boxed{\Delta\theta_{\max}\approx6.2\ \text{s}}
$$

**Answer:** Based on the supplied Bode diagram, approximately 6.2 seconds of *additional* pure time delay can be accommodated to reach the stability boundary. Strict stability requires staying below the unrounded critical delay, under the usual nominal-stability and single relevant gain-crossover assumptions.

The original process already contains 2 seconds of time delay. If the additional delay is placed in the same series loop, the corresponding total pure delay at the boundary is

$$
\theta_{\text{total,critical}}\approx2+6.16=8.16\ \text{s}.
$$

The bonus question's answer is the **additional delay margin**, not the total delay.

**Notation correction:** The denominator of the delay-margin formula in the supplied solution appears to contain the phase angle evaluated at the gain crossover. The denominator must instead contain the **gain crossover angular frequency**, as derived above. This correct formula reproduces the reported numerical answer of 6.2 seconds.

### 7. Physical meaning of phase margin and delay margin

At the gain crossover frequency, the original loop magnitude is 1. The following table uses the nominal phase of −120 degrees and a gain crossover frequency of 0.17 rad/s.

| Additional time delay (s) | Additional phase lag (deg) | New open-loop phase (deg) | Remaining phase margin (deg) |
| ---: | ---: | ---: | ---: |
| 0 | 0.0 | −120.0 | 60.0 |
| 2 | 19.5 | −139.5 | 40.5 |
| 4 | 39.0 | −159.0 | 21.0 |
| 6 | 58.4 | −178.4 | 1.6 |
| 6.16 (approx.) | 60.0 | −180.0 | 0.0 |
| 7 | 68.2 | −188.2 | −8.2 |

As additional delay increases, the phase curve moves downward by an amount proportional to angular frequency. The magnitude curve remains the same. At a delay of approximately 6.16 seconds, the two critical conditions occur at the same frequency: AR = 1 and phase = −180 degrees.

### 8. Summary of Questions 5(b) and 5(c)

| Quantity | Gain margin — 5(b) | Phase/delay margin — 5(c) |
| --- | --- | --- |
| Start from | Phase = −180° | AR = 1 |
| Crossover frequency (rad/s) | 0.6 | 0.17 |
| Read from other plot | AR = 0.2 | Phase = −120° |
| Margin | GM = 5 | PM = 60° |
| Physical result | Gain can increase by 400% to the boundary | Additional delay can increase by about 6.2 s to the boundary |

$$
\boxed{GM=\frac{1}{AR_{OL}(\omega_{pc})}}
$$

$$
\boxed{PM=180^\circ+\phi_{OL}(\omega_{gc})}
$$

$$
\boxed{\Delta\theta_{\max}=\frac{PM_{\text{rad}}}{\omega_{gc}}}
$$

Both answers are derived from the same critical point of the open-loop frequency response. The supplied plot values are used as instructed; the model-versus-plot discrepancy noted in Question 5(b) also applies to the bonus problem's numerical results. If there are multiple relevant unity-gain crossovers, the first destabilizing delay must be determined using a full stability assessment.

# Two mixing tanks with recycle

<img width="581" height="511" alt="Screenshot 2026-12-13 at 5 46 33 PM" src="https://github.com/user-attachments/assets/3a1a598c-0d06-4dde-a37b-d7bb7805f36d" />
<img width="1152" height="864" alt="image" src="https://github.com/user-attachments/assets/8541a68e-f4e8-40eb-bb04-de0b8a0e269b" />


Two perfectly mixed tanks operate at constant volumes. Fresh feed with volumetric flow $F_0$ and species concentration $C_0$ enters Tank 1. Tank 1 sends liquid to Tank 2, where the species is consumed by a first-order reaction. Tank 2 recycles liquid to Tank 1 at flow $F_r$ and discharges the remaining liquid as product.

| Part | Task |
| --- | --- |
| (a) | Derive the balances and obtain the numerical linear state-space model. |
| (b) | Derive the four input-to-output transfer functions and assemble the process transfer matrix. |
| (c) | Calculate the steady-state gain matrix and RGA, then recommend two feedback pairings. |

## (a) Balances and linear state-space model

### Overall balances determine the stream flows

Assume constant liquid density and **constant volume in each tank individually**. The level balances therefore require total inflow to equal total outflow for each tank. Assume the reaction consumes the tracked species without changing the bulk liquid volume. Perfect mixing makes each outlet concentration equal to the concentration in its source tank. In this model the stream flows adjust to satisfy the level balances as $F_r$ changes.

Let $F_{12}$ be the intertank flow and $F_p$ the product flow. Then

$$
\begin{aligned}
\frac{dV_1}{dt}&=F_0+F_r-F_{12}=0
&\Longrightarrow\quad F_{12}&=F_0+F_r,\\
\frac{dV_2}{dt}&=F_{12}-F_r-F_p=0
&\Longrightarrow\quad F_p&=F_{12}-F_r=F_0.
\end{aligned}
$$

### Species balances give the concentration dynamics

The species inventory in tank $i$ is $V_iC_i$. The product rule gives

$$
\frac{d(V_iC_i)}{dt}
=V_i\frac{dC_i}{dt}+C_i\underbrace{\frac{dV_i}{dt}}_{0}
=V_i\frac{dC_i}{dt}.
$$

Thus zero **volume** accumulation still allows **species** accumulation. Each stream contributes a species mass rate $FC$, with units of mass per time. The first-order reaction removes species from Tank 2 at rate $kV_2C_2$.

| Tank | Species inflow | Species outflow | Reaction consumption |
| --- | --- | --- | --- |
| 1 | $F_0C_0+F_rC_2$ | $(F_0+F_r)C_1$ | 0 |
| 2 | $(F_0+F_r)C_1$ | $F_0C_2+F_rC_2$ | $kV_2C_2$ |

$$
\begin{aligned}
V_1\frac{dC_1}{dt}&=F_0C_0+F_rC_2-(F_0+F_r)C_1,\\
V_2\frac{dC_2}{dt}&=(F_0+F_r)C_1-(F_0+F_r+kV_2)C_2.
\end{aligned}
$$

The states and measured outputs are $C_1$ and $C_2$. The manipulated variables (MVs) are $C_0$ and $F_r$. Treat $F_0$, $k$, $V_1$, and $V_2$ as fixed. Divide each balance by its tank volume and call the resulting right-hand sides $f_1(C_1,C_2,C_0,F_r)$ and $f_2(C_1,C_2,C_0,F_r)$.

### Solve for the operating point

Use $V_1=10$, $V_2=5$, $F_0=2$, $\bar F_r=2$, $k=0.3$, and $\bar C_0=10$, with bars denoting nominal steady-state values. Set both accumulation terms to zero and add the balances. The intertank and recycle streams cancel, leaving

$$
0=F_0\bar C_0-(F_0+kV_2)\bar C_2
\quad\Longrightarrow\quad
\bar C_2=\frac{2(10)}{2+0.3(5)}=\frac{40}{7}.
$$

Substitute into Tank 1's steady-state equation:

$$
\bar C_1=\frac{F_0\bar C_0+\bar F_r\bar C_2}{F_0+\bar F_r}
=\frac{55}{7}.
$$

### Linearize around the operating point

Use $x_1=\Delta C_1$, $x_2=\Delta C_2$, $u_1=\Delta C_0$, and $u_2=\Delta F_r$, where every deviation equals the actual value minus its nominal value. Since $\bar C_i$ is constant, $d\Delta C_i/dt=dC_i/dt$. Write $z=(C_1,C_2,C_0,F_r)$ and $\bar z=(\bar C_1,\bar C_2,\bar C_0,\bar F_r)$.

$$
\begin{aligned}
\dot x_1 &= \frac{dC_1}{dt}=f_1(z)\\
&\approx \underbrace{f_1(\bar z)}_{0}
+\left.\frac{\partial f_1}{\partial C_1}\right|_{\bar z}x_1
+\left.\frac{\partial f_1}{\partial C_2}\right|_{\bar z}x_2
+\left.\frac{\partial f_1}{\partial C_0}\right|_{\bar z}u_1
+\left.\frac{\partial f_1}{\partial F_r}\right|_{\bar z}u_2 .
\end{aligned}
$$

Use the same expansion for $\dot x_2=f_2(z)$. In Tank 1, $F_r$ appears as $F_r(C_2-C_1)/V_1$. When taking the partial derivative with respect to $F_r$, hold both concentrations fixed. This gives $(\bar C_2-\bar C_1)/V_1$ at the operating point. Expanding that product directly would also give $u_2(x_2-x_1)/V_1$, which is second order and is dropped. Tank 2 has the opposite concentration difference in its $F_r$ term.

The complete first-order model is

$$
\begin{aligned}
\dot x_1
&=-\frac{F_0+\bar F_r}{V_1}x_1+\frac{\bar F_r}{V_1}x_2
+\frac{F_0}{V_1}u_1+\frac{\bar C_2-\bar C_1}{V_1}u_2,\\
\dot x_2
&=\frac{F_0+\bar F_r}{V_2}x_1-\frac{F_0+\bar F_r+kV_2}{V_2}x_2
+0u_1+\frac{\bar C_1-\bar C_2}{V_2}u_2.
\end{aligned}
$$

In matrix form,

$$
\begin{aligned}
\mathbf x&=\begin{bmatrix}\Delta C_1\\\Delta C_2\end{bmatrix},
&
\mathbf u&=\begin{bmatrix}\Delta C_0\\\Delta F_r\end{bmatrix},\\
\dot{\mathbf x}&=\mathbf A\mathbf x+\mathbf B\mathbf u,
&
\mathbf y&=\begin{bmatrix}x_1\\x_2\end{bmatrix}=\mathbf C\mathbf x+\mathbf D\mathbf u.
\end{aligned}
$$

$$
\mathbf A=\begin{bmatrix}-0.4&0.2\\0.8&-1.1\end{bmatrix},
\qquad
\mathbf B=\begin{bmatrix}0.2&-3/14\\0&3/7\end{bmatrix},
\qquad
\mathbf C=\begin{bmatrix}1&0\\0&1\end{bmatrix},
\qquad
\mathbf D=\begin{bmatrix}0&0\\0&0\end{bmatrix}.
$$

For example, the recycle column of $\mathbf B$ comes from $(40/7-55/7)/10=-3/14$ and $(55/7-40/7)/5=3/7$. Both concentrations are measured directly, so $\mathbf C=\mathbf I$. A flow or feed change first affects the rates of concentration change, so there is no direct input-to-measurement term and $\mathbf D=\mathbf 0$.

## (b) Transfer functions and the process transfer matrix

Let $\mathbf X(s)$, $\mathbf U(s)$, and $\mathbf Y(s)$ be the Laplace transforms of the state, input, and output **deviations**. For transfer functions, start at the nominal steady state so $\mathbf x(0)=\mathbf 0$.

$$
\begin{aligned}
s\mathbf X(s)&=\mathbf A\mathbf X(s)+\mathbf B\mathbf U(s),\\
(s\mathbf I-\mathbf A)\mathbf X(s)&=\mathbf B\mathbf U(s),\\
\mathbf Y(s)&=\big[\mathbf C(s\mathbf I-\mathbf A)^{-1}\mathbf B+\mathbf D\big]\mathbf U(s)
=\mathbf G_p(s)\mathbf U(s).
\end{aligned}
$$

Here $\mathbf Y(s)=\mathbf X(s)$ and $\mathbf G_p(s)=(s\mathbf I-\mathbf A)^{-1}\mathbf B$. First compute

$$
s\mathbf I-\mathbf A=\begin{bmatrix}
s+2/5 & -1/5\\
-4/5 & s+11/10
\end{bmatrix},\qquad
d(s)=\det(s\mathbf I-\mathbf A)
=(s+2/5)(s+11/10)-4/25=s^2+\frac32s+\frac7{25}.
$$

Swap the diagonal entries, flip the signs of the off-diagonal entries, and divide by $d(s)$. Multiplying the resulting inverse by $\mathbf B$ gives

$$
\begin{aligned}
\mathbf G_p(s)
&=\frac1{d(s)}
\begin{bmatrix}s+11/10&1/5\\4/5&s+2/5\end{bmatrix}
\begin{bmatrix}1/5&-3/14\\0&3/7\end{bmatrix}\\
&=\frac1{d(s)}\begin{bmatrix}
s/5+11/50&-3s/14-3/20\\
4/25&3s/7
\end{bmatrix}.
\end{aligned}
$$

For example, the bottom-right numerator is $(4/5)(-3/14)+(s+2/5)(3/7)=3s/7$. The constant terms cancel. Multiply numerator and denominator by 50 to obtain the form shown in the solution.

$$
\boxed{
\underbrace{\begin{bmatrix}\widetilde C_1(s)\\\widetilde C_2(s)\end{bmatrix}}_{\mathbf Y(s)=\mathbf X(s)}
=
\underbrace{\frac{1}{50s^2+75s+14}
\begin{bmatrix}10s+11&-\frac{75}{7}s-\frac{15}{2}\\8&\frac{150}{7}s\end{bmatrix}}_{\mathbf G_p(s)}
\underbrace{\begin{bmatrix}\widetilde C_0(s)\\\widetilde F_r(s)\end{bmatrix}}_{\mathbf U(s)}
}
$$

The tilde denotes the Laplace-transformed deviation here. With $P(s)=50s^2+75s+14$, the four entries are listed below. For each ratio, set the *other* input deviation to zero.

| Output | From $C_0$ with $\Delta F_r=0$ | From $F_r$ with $\Delta C_0=0$ |
| --- | --- | --- |
| $C_1$ | $G_{11}=(10s+11)/P(s)$ | $G_{12}=(-75s/7-15/2)/P(s)$ |
| $C_2$ | $G_{21}=8/P(s)$ | $G_{22}=(150s/7)/P(s)$ |

The dimensions are $(2\times2)(2\times1)=2\times1$. Each entry has units of its row's output divided by its column's input. In the supplied solution, equation (16) lists $P(s)$ as the determinant. The determinant is $d(s)$, and $P(s)=50d(s)$. The boxed transfer matrix is correct.

## (c) Steady-state gain, RGA, and controller pairing

### Calculate the steady-state gain matrix

A steady-state gain is the final output change per unit input step, with the other input fixed. For one channel, an input step of size $\alpha$ gives $Y_i(s)=G_{ij}(s)\alpha/s$. The model's poles lie in the left half-plane, so the final value theorem gives

$$
\Delta y_{i,\infty}
=\lim_{s\to0}sY_i(s)=G_{ij}(0)\alpha.
$$

Evaluate the whole matrix at $s=0$:

$$
\mathbf K=\mathbf G_p(0)
=\frac1{14}\begin{bmatrix}11&-15/2\\8&0\end{bmatrix}
=\begin{bmatrix}11/14&-15/28\\4/7&0\end{bmatrix}.
$$

Rows are output concentrations $(C_1,C_2)$ and columns are inputs $(C_0,F_r)$. In particular, $K_{22}=0$. Adding the two steady-state balances explains the zero directly:

$$
C_{2,\mathrm{ss}}=\frac{F_0 C_0}{F_0+kV_2}.
$$

The internal recycle cancels from the overall balance. For fixed $C_0$, a sustained recycle change can move $C_2$ during the transient, with zero final change.

### Derive the relative gain array

For a candidate pair $u_j\to y_i$, compare two experiments using the same small step in $u_j$:

- **Other loop open.** Hold the other manipulated input fixed and let its output respond freely.
- **Other loop closed.** Use feedback to adjust the other input as needed to return its output to its setpoint. The RGA assumes ideal steady-state regulation of that output.

The open-loop gain is $K_{ij}$ from $\Delta\mathbf y=\mathbf K\Delta\mathbf u$. To find the constrained gain, write $\Delta\mathbf u=\mathbf K^{-1}\Delta\mathbf y$ and hold the other output deviation at zero. Then $\Delta u_j=(\mathbf K^{-1})_{ji}\Delta y_i$. When the reciprocal is defined, the constrained gain is $1/(\mathbf K^{-1})_{ji}$. The ratio gives the RGA formula:

$$
\lambda_{ij}
=\frac{g_{ij,\mathrm{open}}}{g_{ij,\mathrm{constrained}}}
=K_{ij}(\mathbf K^{-1})_{ji},
\qquad
\boldsymbol\Lambda=\mathbf K\circ(\mathbf K^{-1})^{\mathsf T}.
$$

The symbol $\circ$ denotes entry-by-entry multiplication. In this case $\det(\mathbf K)=15/49$, so the inverse exists and is

$$
\mathbf K^{-1}
=\frac{49}{15}
\begin{bmatrix}0&15/28\\-4/7&11/14\end{bmatrix}
=\begin{bmatrix}0&7/4\\-28/15&77/30\end{bmatrix}.
$$

Therefore,

$$
\boldsymbol\Lambda=
\begin{bmatrix}11/14&-15/28\\4/7&0\end{bmatrix}
\circ
\begin{bmatrix}0&-28/15\\7/4&77/30\end{bmatrix}
=
\boxed{\begin{bmatrix}0&1\\1&0\end{bmatrix}}.
$$

### Work through the case of recycle flow controlling Tank 1 concentration

Study $F_r\to C_1$, so the *other* loop is the $C_2$ controller that adjusts $C_0$. The steady-state deviation equations are

$$
\Delta C_{1,\mathrm{ss}}=\frac{11}{14}\Delta C_0-\frac{15}{28}\Delta F_r,
\qquad
\Delta C_{2,\mathrm{ss}}=\frac47\Delta C_0.
$$

| Experiment | Steady-state condition | Gain from $F_r$ to $C_1$ |
| --- | --- | --- |
| Other loop open | Keep $\Delta C_0=0$ by holding the feed concentration fixed. | $-15/28$ |
| Other loop closed | Require $\Delta C_{2,\mathrm{ss}}=0$. The second equation gives $\Delta C_0=0$ as the required final adjustment. | $-15/28$ |

Thus $\lambda_{12}=(-15/28)/(-15/28)=1$. The negative process gain means increasing recycle lowers the final $C_1$. The positive **relative** gain of 1 means that closing the other loop preserves that sign and magnitude at steady state. For the other recommended pair, $C_0\to C_2$, the $C_1$ controller can adjust $F_r$ to hold $C_1$ at setpoint. The final gain to $C_2$ stays at $4/7$ because $F_r$ drops out of the second steady-state equation.

```python
import control as ct
import matplotlib.pyplot as plt
import numpy as np

# Rows: outputs C1, C2. Columns: inputs C0, Fr.
den = [50, 75, 14]
G = [
    [ct.tf([10, 11], den), ct.tf([-75 / 7, -15 / 2], den)],
    [ct.tf([8], den),      ct.tf([150 / 7, 0], den)],
]

inputs = [r"$C_0$", r"$F_r$"]
outputs = [r"$C_1$", r"$C_2$"]
t = np.linspace(0, 30, 600)

fig, axes = plt.subplots(2, 2, figsize=(10, 6), sharex=True)

for i in range(2):
    for j in range(2):
        ax = axes[i, j]
        time, response = ct.step_response(G[i][j], T=t)
        gain = float(ct.dcgain(G[i][j]))

        ax.plot(time, response, label="Unit-step response")
        ax.axhline(gain, color="gray", linestyle="--",
                   label=f"Final value = {gain:.3f}")
        ax.set_title(f"{inputs[j]} → {outputs[i]}")
        ax.set_ylabel(f"Deviation in {outputs[i]}")
        ax.grid(alpha=0.25)
        ax.legend()

fig.supxlabel("Time (model time units)")
fig.suptitle("Two-tank open-loop step responses")
fig.tight_layout()
plt.show()
```

### Recommendation

| Controller | Measures | Adjusts |
| --- | --- | --- |
| $C_1$ controller | $C_1$ | Recycle flow $F_r$ |
| $C_2$ controller | $C_2$ | Feed concentration $C_0$ |

Both selected RGA entries are 1. The diagonal assignment would ask $F_r$ to regulate $C_2$, even though that channel has zero steady-state gain. The recommended loops can still interact during transients. For instance, a recycle step can temporarily move $C_2$ because $G_{22}(s)$ is nonzero for nonzero $s$. Use the full $\mathbf G_p(s)$ to assess those interactions.

<img width="960" height="579" alt="Screenshot 2026-12-13 at 5 52 30 PM" src="https://github.com/user-attachments/assets/9b440943-818a-4166-87b3-c2cc9cd72e81" />

<img width="688" height="447" alt="Screenshot 2026-12-13 at 5 53 29 PM" src="https://github.com/user-attachments/assets/9dc7eac1-9e9a-4e8c-a9f0-2c5266d42251" />




