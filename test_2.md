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

This confirms the internal consistency of the selected free-vortex law at the design point. It is not an independent check using the course's direct-analysis notebook.

### Preliminary off-design discussion

At lower flow, the axial velocity decreases and the relative-flow angles change. At higher flow, the axial velocity increases and the relative-flow angles also change. Those changes affect blade incidence, lift, and the risk of flow separation.

The current free-vortex calculation prescribes the swirl distribution; it does not model how a fixed blade changes its swirl, lift, or pressure rise when the flow rate changes. It therefore cannot reliably predict stall or reverse flow at off-design conditions. Those results require the D3 direct-analysis notebook or a separately defined aerodynamic model.

### Assumptions and limitations

- The D1 design point and pressure estimate are provisional.
- The hub-to-tip ratio is assumed to be $0.40$.
- The free-vortex law is selected to obtain constant axial velocity and constant ideal work across the span.
- The flow is incompressible and axisymmetric.
- Axial velocity is assumed uniform across the annulus.
- The blade count is assumed to be $Z=10$.
- The cascade calculations use $C_D=0.02$ and target $C_L=0.85$.
- The missing course inverse/direct notebooks prevent a full direct-analysis and off-design calculation.
- Before finalizing the blade, the spanwise chord and angles should be checked against the actual pressure target, a valid off-design model, and manufacturing constraints.