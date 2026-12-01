## D2: Mean-Line Analysis and 2D Cascade

D2 analyzes the blade cascade at the fan's mean radius. It uses the mean axial velocity and mean blade speed from D1 to calculate the relative-flow angles, blade pitch, chord, and an initial blade-section design.

The results are preliminary because they depend on the D1 pressure estimate and hub-to-tip assumption.

### Inputs carried forward from D1

- Fan diameter: $D = 0.630\ \text{m}$
- Rotational speed: $N = 1400\ \text{rpm}$
- Flow rate: $Q = 4.722\ \text{m}^3/\text{s}$
- Air density: $\rho = 1.2\ \text{kg}/\text{m}^3$
- Hub-to-tip ratio: $\nu = D_h/D = 0.40$ (provisional assumption)
- Hub diameter: $D_h = 0.252\ \text{m}$
- Mean radius: $r_m = 0.2399\ \text{m}$
- Mean axial velocity: $c_x = 18.03\ \text{m/s}$
- Mean blade speed: $U_m = 35.17\ \text{m/s}$
- Estimated trailing-edge swirl: $c_{\theta 2} = 3.17\ \text{m/s}$

For the blade count, we use $Z=10$, matching the 10-blade Sodeca fan listed in Release 0. This is a starting assumption; the final blade count should be selected as part of the design.

### Mean-radius velocity triangles

At the rotor inlet, the absolute flow is assumed to be axial, so $c_{\theta 1}=0$. The inlet relative velocity has tangential component $w_{\theta 1}=-U_m$.

At the rotor outlet, the absolute tangential velocity is $c_{\theta 2}=3.17\ \text{m/s}$, so the outlet relative tangential component is $w_{\theta 2}=c_{\theta 2}-U_m$.

The inlet relative-flow angle is:

$$
\beta_1
= \tan^{-1}\left(\frac{U_m}{c_x}\right)
= \tan^{-1}\left(\frac{35.17}{18.03}\right)
\approx 62.85^\circ
$$

The outlet relative-flow angle is:

$$
\beta_2
= \tan^{-1}\left(\frac{U_m-c_{\theta 2}}{c_x}\right)
= \tan^{-1}\left(\frac{35.17-3.17}{18.03}\right)
\approx 60.60^\circ
$$

The relative-flow turning is therefore:

$$
\epsilon = \beta_1-\beta_2
\approx 2.26^\circ
$$

The small turning angle follows from the low provisional pressure rise estimated in D1.

The mean relative-flow angle is:

$$
\tan\beta_\infty
= \frac{1}{2}\left(\tan\beta_1+\tan\beta_2\right)
$$

$$
\beta_\infty \approx 61.77^\circ
$$

### Blade pitch

The circumferential pitch at the mean radius is the distance between neighboring blades:

$$
s = \frac{2\pi r_m}{Z}
= \frac{2\pi(0.2399)}{10}
\approx 0.1507\ \text{m}
$$

Thus the mean-radius pitch is approximately $150.7\ \text{mm}$.

### Diffusion-factor limit and minimum chord

We use the D2 target diffusion factor $DF=0.5$ as an initial upper limit. The Lieblein diffusion-factor relation used in the notebook is:

$$
DF =
\left(1-\frac{\cos\beta_1}{\cos\beta_2}\right)
+\frac{1}{2}\frac{s}{l}\cos\beta_1
\left(\tan\beta_1-\tan\beta_2\right)
$$

Solving for the maximum pitch-to-chord ratio gives:

$$
\frac{s}{l}_{\max}\approx 10.70
$$

The corresponding minimum chord is:

$$
l_{\min} = \frac{s}{(s/l)_{\max}}
= \frac{0.1507}{10.70}
\approx 0.0141\ \text{m}
= 14.1\ \text{mm}
$$

This is only the minimum chord from the $DF=0.5$ limit. At this chord, the predicted lift coefficient is approximately $C_L=1.74$, which is high for the target design. The Howell camber calculation also becomes invalid at this spacing because its denominator becomes negative. Therefore, the $14.1\ \text{mm}$ chord is not selected as the design chord.

### Chord iteration to target lift coefficient

The D2 notebook estimates lift coefficient using:

$$
C_{L,0} =
2\frac{s}{l}\cos\beta_\infty
\left(\tan\beta_1-\tan\beta_2\right)
$$

This first estimate assumes no drag and no head loss. Using the maximum pitch-to-chord ratio gives $C_{L,0}\approx1.78$.

Including a typical drag coefficient of $C_D=0.02$:

$$
C_L = C_{L,0}-C_D\tan\beta_\infty
$$

At the minimum chord, this gives $C_L\approx1.74$, which is above the preferred value of about 1.0.

We therefore increase the chord to reduce $s/l$. Iterating for $C_L\approx0.8$ gives:

$$
\frac{s}{l}\approx5.03
$$

$$
l = \frac{s}{s/l}
= \frac{0.1507}{5.03}
\approx0.0300\ \text{m}
=30.0\ \text{mm}
$$

The corresponding solidity is:

$$
\sigma = \frac{l}{s}
= \frac{1}{s/l}
\approx0.199
$$

For this chord, the lift estimate is:

$$
C_{L,0}\approx0.837
$$

$$
C_L = C_{L,0}-0.02\tan(61.77^\circ)
\approx0.800
$$

The diffusion factor is:

$$
DF\approx0.273
$$

This is below the target limit of 0.5. The 30 mm chord is therefore a preliminary candidate based on the chosen $C_L$ target and the D2 equations. It should be checked against the final fan pressure target, blade geometry, and manufacturing constraints.

### Camber and stagger estimates

For Howell's rule, the notebook uses:

$$
\delta^* = m\theta\left(\frac{s}{l}\right)^n
$$

where $n=0.5$ for a fan cascade. For a circular camber line, $a/l=0.5$, so:

$$
m = 0.23\left(\frac{2a}{l}\right)^2+\frac{\beta_2}{500}
\approx0.351
$$

Using the notebook's relation:

$$
\theta =
\frac{\epsilon}{1-m(s/l)^{1/2}}
$$

we obtain:

$$
\theta\approx10.64^\circ
$$

The nominal deviation is:

$$
\delta^*
= m\theta(s/l)^{1/2}
\approx8.38^\circ
$$

Assuming zero incidence, the inlet blade angle is $\beta'_1=\beta_1$. From the stated relationship $\epsilon=\theta-\delta^*$, the outlet blade angle is:

$$
\beta'_2=\beta'_1-\theta
=\beta_2-\delta^*
\approx52.21^\circ
$$

The stagger angle is:

$$
\xi = \frac{1}{2}(\beta'_1+\beta'_2)
\approx57.53^\circ
$$

**Notebook sign note:** the written derivation implies $\beta'_2=\beta_2-\delta^*$, but the sample code sets `beta_blade_2 = beta_2 + delta`. Those two definitions are inconsistent. The values above follow the derivation and angle definitions printed in the notebook. The sign convention should be checked with the instructor or course reference before using the stagger angle in CAD.

### Preliminary D2 result

| Quantity | Preliminary value |
|---|---:|
| Blade count, $Z$ | 10 |
| Mean-radius pitch, $s$ | 150.7 mm |
| Inlet relative-flow angle, $\beta_1$ | 62.85° |
| Outlet relative-flow angle, $\beta_2$ | 60.60° |
| Flow turning, $\epsilon$ | 2.26° |
| Selected preliminary chord, $l$ | 30.0 mm |
| Pitch-to-chord ratio, $s/l$ | 5.03 |
| Solidity, $l/s$ | 0.199 |
| Lift coefficient, $C_L$ | 0.80 |
| Diffusion factor, $DF$ | 0.273 |
| Camber angle, $\theta$ | 10.64° |
| Deviation angle, $\delta^*$ | 8.38° |
| Stagger angle, $\xi$ | 57.53° |

### Assumptions and limitations

- The flow, speed, pressure, and power estimates from D1 are treated as one provisional operating point.
- The hub-to-tip ratio is assumed to be 0.40.
- The blade count is assumed to be 10, based on the Sodeca example in Release 0.
- Inlet flow is axial, with no inlet swirl.
- Axial velocity is uniform across the annulus.
- Air density is $1.2\ \text{kg}/\text{m}^3$.
- The drag coefficient is assumed to be $C_D=0.02$.
- The target lift coefficient is $C_L\approx0.8$.
- The 30 mm chord and resulting camber/stagger values are preliminary. D3's radial-equilibrium analysis and a confirmed pressure target may change them.