# Release 1 — Design

For the design part of this project, we will work through the design modules seen in class and define the variables needed to develop our axial fan. D1 provides preliminary estimates for the fan operating point. These estimates will be refined as we develop the mean-line, radial-equilibrium, and blade designs.

## D1: Preliminary Estimates

For a first calculation, we treat the maximum airflow and maximum rotational speed as one provisional design point. We still need to confirm whether they are intended to occur together.

### Project specifications

- Fan diameter: $D = 0.630\ \text{m}$
- Rotational speed: $N = 1400\ \text{rpm}$
- Angular speed: $\omega = 146.6\ \text{rad/s}$
- Airflow rate: $Q = 17{,}000\ \text{m}^3/\text{h} = 4.722\ \text{m}^3/\text{s}$
- Electrical power input: $P_e = 1700\ \text{W}$
- Air density: $\rho = 1.2\ \text{kg}/\text{m}^3$ (assumed)

### Efficiency reference and preliminary pressure rise

The closest comparable fan in Release 0 is the Soler & Palau HCFB/4-630/H. At its best-efficiency point, the manufacturer lists a flow rate of $11{,}483\ \text{m}^3/\text{h}$, a static pressure rise of $175\ \text{Pa}$, absorbed power of $1573\ \text{W}$, rotational speed of $1345\ \text{rpm}$, and a static efficiency of $35.5\%$. The manufacturer lists its maximum flow rate of $17{,}230\ \text{m}^3/\text{h}$ separately; these are different operating points.

For a preliminary estimate, we assume our fan has the same overall static efficiency as this comparable fan:

$$
\eta_{\mathrm{static}} = 0.355
$$

The 1700 W value is treated as electrical input. We use the overall static efficiency to account for the conversion of electrical input into useful static air power. We do not apply another assumed motor efficiency on top of it, because that would risk counting motor losses twice.

The estimated useful static air power is:

$$
P_{\mathrm{static,air}}
= \eta_{\mathrm{static}} P_e
= 0.355(1700)
= 603.5\ \text{W}
$$

Since static air power is $Q\Delta p_s$, the estimated static pressure rise is:

$$
\Delta p_s
= \frac{P_{\mathrm{static,air}}}{Q}
= \frac{603.5}{4.722}
\approx 127.8\ \text{Pa}
$$

This is a provisional estimate, not a measured value or a confirmed project requirement. The reference efficiency applies at its best-efficiency point, not at our proposed maximum airflow. The estimate must be updated when the team has a specified pressure target or a fan curve for the intended operating point.

### Hub assumption and mean axial velocity

The comparable fan's public documentation gives its impeller diameter and mounting dimensions, but not its hub diameter. We therefore use a provisional hub-to-tip ratio of $0.40$. This is a design assumption for our fan, not a measurement of the S&P model. A hub-to-tip ratio around this value is reported for low-pressure axial fans.


The hub diameter is:

$$
D_h = 0.40D = 0.252\ \text{m}
$$

The hub and tip radii are:

$$
r_h = \frac{D_h}{2} = 0.126\ \text{m}
$$

$$
r_t = \frac{D}{2} = 0.315\ \text{m}
$$

The flow area is the annular area between the hub and the fan tip:

$$
A = \frac{\pi}{4}(D^2-D_h^2)
= \frac{\pi}{4}(0.630^2-0.252^2)
\approx 0.2618\ \text{m}^2
$$

The mean axial velocity is therefore:

$$
c_x = \frac{Q}{A}
= \frac{4.722}{0.2618}
\approx 18.0\ \text{m/s}
$$

This is greater than the estimate from the full disk area because the hub reduces the area available for airflow.

The D1 notebook uses the RMS mean radius for the later three-dimensional analysis:

$$
r_m = \sqrt{\frac{r_h^2+r_t^2}{2}}
\approx 0.2399\ \text{m}
$$

The angular speed is:

$$
\omega = \frac{2\pi N}{60}
= \frac{2\pi(1400)}{60}
\approx 146.6\ \text{rad/s}
$$

The blade speed at the mean radius is:

$$
U_m = \omega r_m
= 146.6(0.2399)
\approx 35.2\ \text{m/s}
$$

For reference, the blade tip speed is:

$$
U_{\mathrm{tip}} = \omega r_t
= 146.6(0.315)
\approx 46.2\ \text{m/s}
$$

### Trailing-edge tangential velocity

The estimated pressure rise of $127.8\ \text{Pa}$ is a static pressure rise. Euler's equation relates blade speed and swirl to the total pressure rise. Assuming no inlet swirl and equal inlet and outlet axial velocities, we account for the outlet swirl's dynamic pressure:

$$
\Delta p_0 = \rho U_m c_{\theta 2}
$$

$$
\Delta p_s = \Delta p_0 - \frac{1}{2}\rho c_{\theta 2}^2
$$

Solving these equations using $\Delta p_s = 127.8\ \text{Pa}$ gives:

$$
c_{\theta 2}
= U_m - \sqrt{U_m^2-\frac{2\Delta p_s}{\rho}}
\approx 3.17\ \text{m/s}
$$

The corresponding total pressure rise is:

$$
\Delta p_0 = \rho U_m c_{\theta 2}
\approx 133.8\ \text{Pa}
$$

These are first-order mean-flow estimates. They assume uniform axial velocity across the annulus, no inlet swirl, equal inlet and outlet axial velocities, and a hub-to-tip ratio of $0.40$.

### Dimensionless coefficients

The flow coefficient is:

$$
\phi = \frac{Q}{\omega D^3}
= \frac{4.722}{146.6(0.630)^3}
\approx 0.129
$$

The pressure coefficient, using the estimated total pressure rise, is:

$$
\psi = \frac{\Delta p_0}{\rho\omega^2D^2}
= \frac{133.8}{1.2(146.6)^2(0.630)^2}
\approx 0.0131
$$

The hydraulic power corresponding to the estimated total pressure rise is:

$$
P_h = Q\Delta p_0
= 4.722(133.8)
\approx 632\ \text{W}
$$

The hydraulic power coefficient is:

$$
\hat{P}
= \frac{P_h}{\rho\omega^3D^5}
= \phi\psi
\approx 0.00168
$$

The difference between the hydraulic power and the 1700 W electrical input represents conversion losses under these assumptions.

### Cordier diagram

Using the specific-diameter and specific-speed definitions from D1:

$$
D_s =
\frac{D(\Delta p_0/\rho)^{1/4}}{\sqrt{Q}}
\approx 0.942
$$

$$
\Omega_s =
\frac{\omega\sqrt{Q}}{(\Delta p_0/\rho)^{3/4}}
\approx 9.28
$$

The fan should therefore be plotted at approximately:

$$
(D_s,\Omega_s) = (0.94,\ 9.28)
$$

This point lies in the high-specific-speed, low-specific-diameter region associated with axial-flow machines, which agrees with the selected fan type. The Cordier diagram is an empirical guide to machine type and efficient operating regions; it does not validate the fan's actual performance at the proposed operating point.


### Assumptions and limitations

- The maximum airflow, maximum rotational speed, and estimated power are provisionally treated as one operating point. This needs confirmation.
- The electrical input power is $1700\ \text{W}$.
- The overall static efficiency is assumed to be $35.5\%$, based on a comparable fan's best-efficiency point.
- The estimated static pressure rise is $127.8\ \text{Pa}$. It is not a confirmed pressure target.
- The hub-to-tip ratio is assumed to be $0.40$, giving a provisional hub diameter of $252\ \text{mm}$. The S&P documentation does not publish its hub diameter.
- Air density is assumed to be $1.2\ \text{kg}/\text{m}^3$.
- Inlet swirl is assumed to be zero.
- Axial velocity is assumed uniform across the annulus, and inlet and outlet axial velocities are assumed equal.
- The efficiency taken from the comparable fan is measured at its best-efficiency point, not at its maximum flow. The project pressure estimate must be updated when the actual system requirement or fan curve is available.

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


## D3: Radial Equilibrium and Preliminary Spanwise Design

D3 extends the D2 mean-radius design across the blade span, from hub to tip. It uses the radial-equilibrium equation (REE) to estimate how the axial and tangential velocity components vary with radius.


### Inputs carried forward

- Fan diameter: $D = 0.630\ \text{m}$
- Rotational speed: $N = 1400\ \text{rpm}$
- Angular speed: $\omega = 146.6\ \text{rad/s}$
- Hub-to-tip ratio: $\nu = 0.40$ (provisional)
- Hub radius: $r_h = 0.126\ \text{m}$
- Tip radius: $r_t = 0.315\ \text{m}$
- Mean radius: $r_m = 0.2399\ \text{m}$
- Flow rate: $Q = 4.722\ \text{m}^3/\text{s}$
- Mean axial velocity: $c_x = 18.03\ \text{m/s}$
- Mean-radius outlet swirl from D1: $c_{\theta,m} = 3.17\ \text{m/s}$
- Estimated total pressure rise from D1: $\Delta p_0 \approx 133.8\ \text{Pa}$
- Number of blades: $Z = 10$ (provisional, based on the Sodeca example)
- Target lift coefficient: $C_L = 0.85$
- Assumed drag coefficient: $C_D = 0.02$

### Radial-equilibrium equation

For an incompressible flow with axisymmetric mean properties, the radial momentum balance is:

$$
\frac{1}{\rho}\frac{dp}{dr}
= \frac{c_\theta^2}{r}
$$

Combining this with the radial variation of total pressure gives the commonly used form:

$$
c_x\frac{dc_x}{dr}
+ \frac{c_\theta}{r}
\frac{d(rc_\theta)}{dr}
= 0
$$

This equation links the radial distributions of axial velocity $c_x(r)$ and tangential velocity $c_\theta(r)$. A swirl distribution must be selected before the corresponding velocity and blade-angle distributions can be estimated.

### Inverse design: choose a free-vortex swirl law

As a first design choice, use a free-vortex distribution:

$$
c_\theta(r)r = K
$$

Therefore:

$$
c_\theta(r) = \frac{K}{r}
$$

For this distribution, $d(rc_\theta)/dr=0$. The REE then gives:

$$
\frac{dc_x}{dr}=0
$$

So the axial velocity remains constant across the span. We choose $K$ so that the swirl at the mean radius matches D1:

$$
K = c_{\theta,m}r_m
= 3.17(0.2399)
\approx 0.7607\ \text{m}^2/\text{s}
$$

The resulting swirl distribution is:

$$
c_\theta(r)=\frac{0.7607}{r}
$$

The Euler work per unit mass is:

$$
\Delta h_0(r)=\omega r c_\theta(r)
$$

Because $r c_\theta(r)=K$, the work is constant across the span:

$$
\Delta p_0(r)=\rho\omega K
\approx 133.8\ \text{Pa}
$$

This matches the provisional D1 total pressure rise.

The constant axial velocity is set by the required flow through the annulus:

$$
c_x =
\frac{Q}{\pi(r_t^2-r_h^2)}
\approx 18.03\ \text{m/s}
$$

### Spanwise blade-angle and chord estimates

At each radius, the blade speed and relative-flow angles are estimated from:

$$
U(r)=\omega r
$$

$$
\beta_1(r)
= \tan^{-1}\left(\frac{U(r)}{c_x}\right)
$$

$$
\beta_2(r)
= \tan^{-1}\left(\frac{U(r)-c_\theta(r)}{c_x}\right)
$$

For each station, the pitch is:

$$
s(r)=\frac{2\pi r}{Z}
$$

Using the D2 cascade relation and $C_D=0.02$, the local chord is selected to target $C_L=0.85$. The diffusion factor is then checked against the D3 target of $DF<0.5$.

| Span station | Radius $r$ (m) | $c_\theta$ (m/s) | $\beta_1$ | $\beta_2$ | Pitch $s$ (mm) | Chord $l$ (mm) | $C_L$ target | $DF$ |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Hub | 0.1260 | 6.04 | 45.69° | 34.59° | 79.2 | 46.4 | 0.85 | 0.351 |
| 25% span | 0.1733 | 4.39 | 54.62° | 49.36° | 108.9 | 37.1 | 0.85 | 0.318 |
| Mean radius | 0.2399 | 3.17 | 62.85° | 60.60° | 150.7 | 28.3 | 0.85 | 0.285 |
| 75% span | 0.2678 | 2.84 | 65.32° | 63.65° | 168.2 | 25.6 | 0.85 | 0.276 |
| Tip | 0.3150 | 2.42 | 68.67° | 67.61° | 197.9 | 21.9 | 0.85 | 0.265 |

The target lift coefficient and diffusion factor are met in this preliminary calculation. The chord decreases from approximately $46\ \text{mm}$ near the hub to $22\ \text{mm}$ near the tip. These values are a starting distribution for the blade design, not final manufacturing dimensions.

### Direct-analysis check at the design point

For the chosen free-vortex law, the REE predicts constant axial velocity. Integrating that velocity over the annular area gives:

$$
Q_{\mathrm{check}}
= \int_{r_h}^{r_t} 2\pi r c_x\,dr
= \pi c_x(r_t^2-r_h^2)
\approx 4.722\ \text{m}^3/\text{s}
$$

This recovers the D1 design flow. Euler's equation also gives the same spanwise total pressure rise:

$$
\Delta p_0(r)=\rho\omega r c_\theta(r)
=\rho\omega K
\approx133.8\ \text{Pa}
$$

This confirms the internal consistency of the selected free-vortex law at the design point. 

### Preliminary off-design discussion

At lower flow, the axial velocity decreases and the relative-flow angles change. At higher flow, the axial velocity increases and the relative-flow angles also change. Those changes affect blade incidence, lift, and the risk of flow separation.

The current free-vortex calculation prescribes the swirl distribution; it does not model how a fixed blade changes its swirl, lift, or pressure rise when the flow rate changes. It therefore cannot reliably predict stall or reverse flow at off-design conditions. 

### Assumptions and limitations

- The D1 design point and pressure estimate are provisional.
- The hub-to-tip ratio is assumed to be $0.40$.
- The free-vortex law is selected to obtain constant axial velocity and constant ideal work across the span.
- The flow is incompressible and axisymmetric.
- Axial velocity is assumed uniform across the annulus.
- The blade count is assumed to be $Z=10$.
- The cascade calculations use $C_D=0.02$ and target $C_L=0.85$.
- Before finalizing the blade, the spanwise chord and angles should be checked against the actual pressure target, a valid off-design model, and manufacturing constraints.