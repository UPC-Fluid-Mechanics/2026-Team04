# 1. INTRODUCTION

## Role Assignments

| Name | Role |
|------|------|
|   Àlex Ruiz   | Design     |
|   Marçal Garreta   | CFD     |
|   Guillem Carreta   | Experimentation     |

## Specifications of the axial fan of the project

The axial fan specifications have been established based on the project requirements and the characteristics of comparable industrial axial fans available on the market. These parameters define the main operating limits of the fan and will serve as a reference for the design process, CFD simulations, and experimentation.

- Diameter: 630 mm
- Maximum Rotational Speed: 1400 rpm  
- Maximum Airflow Rate: 17000 m³/h
- Estimated Power Consumption: 1700 W

## Group regulations

### 1. Communication & Meetings
* **Primary Channels:** WhatsApp for urgent matters and daily communication; GitHub for version control and code/CFD script repository.
* **Weekly Sync:** Meetings will take place every weekend, depenending on the availability of group members.

### 2. Workflow & Deliverables
* **Deadlines:** Individual tasks assigned to each role (Design, CFD, Experimentation) must be completed at least **24 hours before** the main submission deadline to allow peer review.
* **Repository Management:** All CAD models, mesh files, CFD scripts, and test logs must be regularly committed to the official team GitHub repository.

### 3. Decision Making & Quality Standards
* **Consensus:** Technical decisions (e.g., selecting blade profile, mesh refine criteria) will be made by consensus. In case of disagreement, a majority vote will decide.
* **Role Accountability:** Each member is responsible for the technical accuracy of their assigned area (Àlex: CAD/Design, Marçal: CFD Simulations, Guillem: Experimental Setup).

## Applications of our design

Industrial axial extraction fans are commonly used in warehouses, manufacturing facilities, workshops, and other large industrial spaces where high volumes of air need to be extracted.

The proposed fan is designed for an industrial warehouse, and is intended to remove hot, humid, contaminated, or stagnant air and improve overall ventilation.

The fan performance will be evaluated through theoretical calculations, CFD simulations, and experimental testing, focusing on airflow, pressure rise, power consumption, and aerodynamic efficiency.


## Industrial Axial Fan Examples

### Soler & Palau - HCFB/4-630/H

- Wall-mounted axial fan with fiberglass reinforced plastic propeller
- Single-Phase (HCFB) motor, 4 poles, IP65, F class (operating temperatures between -40ºC and +70ºC), thermal protection incorporated.

#### Technical Specifications:

Diameter: 630 mm  
Blades:   
Weight: 25 kg  
Motor Power: 1573 W  
Max. Speed: 1380 rpm  
Max. Flow Rate: 17230 m³/h   

### Sodeca - HC-71-6T/H IE3

- Wall-mounted axial fan with fiberglass reinforced plastic propeller with IP55 engine. (HC-71-6T/H IE3)
- Three-Phase motor
- High flow
- Technical data sheet: "https://d7rh5s3nxmpy4.cloudfront.net/CMP2671/files/1/SE07_HC_2019ES.pdf"


#### Technical Specifications:

Diameter:  0.71 m  
Blades:  10 blades 
Weight: 39 Kg  
Motor Power: 750 W  
Max. Speed: 940 RPM  
Max. Flow Rate: 17300 m**3/h  

### Systemair AW 630D4-2

- Wall-mounted axial fan with a square mounting plate and an aerodynamically designed impeller made of die-cast aluminium.
- Three-phase external rotor motor, four poles, IP54 protection and Class F insulation. The motor includes thermal contacts to prevent overheating and supports speed control.
<!-- https://www.systemair.com/en-rs/products/fans/axial-fans/aw -->
<!-- https://planetaklimata.com.ua/instr/Systemair/Systemair_Fans_AW_Data_sheet_Eng.pdf -->

#### Technical Specifications

Diameter: 630 mm  
Blades: 7
Weight: 32 kg  
Motor Power: 1900 W  
Max. Speed: 1340 rpm  
Max. Flow Rate: 17800 m³/h

# 2. Data of Selected Fan

## Thecnical specification of the projects (Selected fan)
### Soler & Palau - HCFB/4-630/H

- Wall-mounted axial fan with fiberglass reinforced plastic propeller
- Single-Phase (HCFB) motor, 4 poles, IP65, F class (operating temperatures between -40ºC and +70ºC), thermal protection incorporated.

#### Technical Specifications:

Diameter: 630 mm  
Blades: 7 blades   
Weight: 25 kg  
Motor Power: 1573 W  
Max. Speed: 1380 rpm  
Max. Flow Rate: 17230 m³/h

# 3. DESIGN

For the design part of this project, we will work through the design modules seen in class and define the variables needed to develop our axial fan. D1 provides preliminary estimates for the fan operating point. These estimates will be refined as we develop the mean-line, radial-equilibrium, and blade designs.

## D1 — Preliminary estimates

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

## D2 — Mean-line analysis and 2D cascade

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

The mean relative-flow angle is denoted by $\beta_m$:

$$
\tan\beta_m
= \frac{1}{2}\left(\tan\beta_1+\tan\beta_2\right)
$$

$$
\beta_m \approx 61.77^\circ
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

### Chord iteration for target lift coefficient

The D2 notebook estimates lift coefficient using:

$$
C_{L,0} =
2\frac{s}{l}\cos\beta_m
\left(\tan\beta_1-\tan\beta_2\right)
$$

This first estimate assumes no drag and no head loss. Using the maximum pitch-to-chord ratio gives $C_{L,0}\approx1.78$.

Including a typical drag coefficient of $C_D=0.02$:

$$
C_L = C_{L,0}-C_D\tan\beta_m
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

## D3 — Radial equilibrium and preliminary spanwise design

D3 extends the D2 mean-radius design across the blade span, from hub to tip. It uses the radial-equilibrium equation (REE) to estimate how the axial and tangential velocity components vary with radius.

### Inputs carried forward from D1 and D2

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

### Inverse design: free-vortex swirl law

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

## D4 — Blade section and rotor design

### Questions from the D4 notebook

#### 1. Hub axial velocity limit and flow phenomenon

Castegnaro identifies a root/hub axial-velocity limit to retain margin against back-flow (reverse flow) at the hub. The intended engineering constraint is that the local exit axial velocity should not fall below about 40% of the reference axial velocity:

$$
\frac{c_{a2,r}}{c_a} \gtrsim 0.4.
$$

The searchable text extraction of the thesis prints $\leq 0.4$ while describing this as a minimum and as protection against back-flow. Those statements conflict physically: a minimum-velocity floor is a lower bound. We therefore interpret the intended limit as approximately $\geq 0.4$ and flag the printed inequality for confirmation against the original thesis page. This is a design constraint for the hub region, where excessive deceleration can cause the axial component to approach zero and reverse. 

#### 2. Why diffusion factor varies from hub to tip

A single diffusion factor would impose the same blade-row loading everywhere, even though relative velocity, turning, Reynolds number, and three-dimensional loss mechanisms vary with radius. Castegnaro recommends a spanwise distribution, with a higher value near the root (about $0.55$–$0.60$) and a lower value at the tip (about $0.40$–$0.45$). Lower tip loading limits the additional losses associated with tip clearance, leakage vortices, and strong local diffusion, reducing the risk of separation and preserving efficiency. The exact distribution is tuned with the velocity triangles, solidity, and target lift distribution; it is not a universal fixed law.

The D3 table in this document gives $DF=0.351$ at the hub and $DF=0.265$ at the tip. Both values are below Castegnaro's cited ranges. Review the D3 loading and chord design before the final rotor design is frozen; the D4 airfoil analysis below uses the D3 radii, chords, and velocity triangles as provided.

#### 3. NACA 65(1)-212 reference incidence and coefficients

The notebook does not specify a Reynolds number for the AirfoilTools lookup, so use $Re=500{,}000$ as an explicit reference and identify the angle with maximum $C_L/C_D$. A graph-level estimate is:

$$
\alpha_{d,65(1)-212} \approx 1.8^\circ,\qquad
C_L \approx 0.40,\qquad
C_D \approx 0.0064,\qquad
\frac{C_L}{C_D} \approx 63.
$$

These are approximate 2D polar values at the best-efficiency incidence; results depend on Reynolds number and transition setting. The $Re=500{,}000$ estimate is cross-checked against a published smooth-airfoil curve fit and should be treated as a graph-level estimate, not exact data. The D4 station Reynolds numbers are approximately $70{,}000$–$73{,}000$, substantially below the reference value. These figures answer the notebook's airfoil-comparison question; the D4 stagger results below come from NeuralFoil at the listed station Reynolds numbers.

### Purpose

D4 uses the standard NACA 65-410 profile, evaluates its aerodynamic performance with NeuralFoil at each D3 station Reynolds number, and determines the stagger required for CAD.

### Inputs and calculation procedure

- Rotor diameter: $D=0.630\ \text{m}$; hub-to-tip radius: $0.126$–$0.315\ \text{m}$.
- Blade count: $Z=10$, carried over from the D3 design.
- Airfoil: standard NACA 65-410, using the normalized coordinates in `D4_CAD_sections/NACA65-410_normalized_coordinates.csv`.
- D3 target lift coefficient: $C_L=0.85$ at all five stations. Chord, radius, and velocity-triangle inputs are taken from the D3 table above.
- Mean relative speed is calculated as $W_m=\sqrt{c_x^2+(U-c_\theta/2)^2}$ and local Reynolds number as $Re=\rho W_m c/\mu$.
- NeuralFoil uses `model_size="large"` and sweeps incidence from $-5^\circ$ to $15^\circ$ in $1^\circ$ steps. Design incidence is interpolated at $C_L=0.85$; $C_D$ and $C_L/C_D$ are interpolated at that incidence.
- Stagger is defined as $\xi=\beta_m-\alpha_d$, where $\beta_m$ is the D3 mean relative-flow angle and $\alpha_d$ is the incidence required to reach the D3 lift target.

### Method

The airfoil geometry is fixed to the standard NACA 65-410 coordinates; D4 does not generate a new camber line. The NACA 65-410 has a nominal design lift coefficient of $0.40$, while the D3 blade design requires $C_L=0.85$. The polar analysis therefore finds the incidence at which the fixed profile reaches the higher D3 target. This operating condition is above the profile's nominal design lift and should be checked for margin to stall in CFD or testing. Reynolds number and design incidence vary slightly along the span. Stagger is calculated from $\xi=\beta_m-\alpha_d$.

### NeuralFoil and stagger results

| Station | Radius (m) | Chord (mm) | $Re$ | $W_m$ (m/s) | $\beta_m$ (deg) | $\alpha_d$ (deg) | $C_L$ | $C_D$ | $C_L/C_D$ | Stagger $\xi$ (deg) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Hub | 0.1260 | 46.4 | 73,046 | 23.745 | 40.5964 | 6.0535 | 0.850 | 0.0253 | 33.65 | 34.5429 |
| 25% span | 0.1733 | 37.1 | 72,292 | 29.391 | 52.1601 | 6.0592 | 0.850 | 0.0254 | 33.51 | 46.1009 |
| Mean radius | 0.2399 | 28.3 | 71,519 | 38.118 | 61.7705 | 6.0651 | 0.850 | 0.0255 | 33.36 | 55.7054 |
| 75% span | 0.2678 | 25.6 | 71,141 | 41.916 | 64.5228 | 6.0680 | 0.850 | 0.0255 | 33.29 | 58.4548 |
| Tip | 0.3150 | 21.9 | 70,345 | 48.449 | 68.1520 | 6.0743 | 0.850 | 0.0257 | 33.14 | 62.0778 |

At the mean radius, the stagger is:

$$
\xi = \beta_m - \alpha_d = 61.7705^\circ - 6.0651^\circ = 55.7054^\circ.
$$

The stagger increases toward the tip because the D3 mean relative-flow angle increases substantially with radius, while the NeuralFoil incidence is nearly constant across the span.

For CAD, use the standard normalized NACA 65-410 profile scaled to each D3 chord. The scaled coordinate files are `NACA65-410_R1_hub_46.4mm.csv`, `NACA65-410_R1_25pct_span_37.1mm.csv`, `NACA65-410_R1_mean_radius_28.3mm.csv`, `NACA65-410_R1_75pct_span_25.6mm.csv`, and `NACA65-410_R1_tip_21.9mm.csv`. Place the sections at their listed radii and rotate each by its stagger angle using a consistent quarter-chord stacking line and rotation sign. Loft the sections and circular-pattern the blade ten times at $36^\circ$ spacing.

## Overall assumptions and limitations

### Operating point and performance estimates

- The maximum airflow rate, maximum rotational speed, and estimated electrical power are provisionally treated as one operating point. Their coincidence has not been confirmed.
- The electrical input power is $P_e=1700\ \text{W}$. The overall static efficiency of $35.5\%$ is transferred from the comparable Soler & Palau fan at its best-efficiency point and applied once to the electrical input; no additional motor efficiency is applied.
- The estimated static pressure rise is $\Delta p_s\approx127.8\ \text{Pa}$, and the estimated total pressure rise is $\Delta p_0\approx133.8\ \text{Pa}$. These are provisional estimates, not confirmed system requirements.
- The comparable fan's best-efficiency point differs from its maximum-flow point. Applying that efficiency at the proposed project duty is an approximation.

### Geometry and flow model

- The hub-to-tip ratio is assumed to be $\nu=0.40$, giving $D_h=0.252\ \text{m}$, $r_h=0.126\ \text{m}$, and $r_t=0.315\ \text{m}$. The reference fan's hub diameter is not published; this is a project assumption.
- Air density is taken as $\rho=1.2\ \text{kg}/\text{m}^3$.
- Inlet flow is axial with zero inlet swirl. Axial velocity is assumed uniform across the annulus, and inlet and outlet axial velocities are treated as equal for the D1 Euler estimate.
- The D3 analysis assumes incompressible, axisymmetric flow. The selected free-vortex law gives constant ideal work and, for the adopted radial-equilibrium model, constant axial velocity across the span.

### Cascade and blade-design inputs

- The blade count is provisionally $Z=10$, based on the Sodeca example in Release 0.
- The cascade calculations use $C_D=0.02$. D2 uses $C_L\approx0.80$ for its preliminary mean-radius chord; D3 uses $C_L=0.85$ for the spanwise chord estimates. The D3 spanwise design supersedes the D2 single-radius chord for preliminary blade geometry.
- The D2 design uses a preliminary diffusion-factor limit of $DF<0.5$. The D3 values meet that limit, but the D4 question cites a recommended spanwise range that the D3 values do not meet.
- The D2 chord, camber, and stagger are preliminary. The D3 spanwise chord and angles also require confirmation against the final pressure target, off-design behavior, and manufacturing constraints.
- The D2 notebook's written deviation-angle derivation and sample-code sign for $\beta'_2$ differ. The reported D2 stagger follows the written derivation; confirm the sign convention before using it in CAD.

### D4 airfoil analysis

- D4 uses the standard fixed NACA 65-410 coordinates. Its nominal design lift coefficient is $0.40$, while the D3 blade design target is $C_L=0.85$; therefore the analyzed operating incidence is above the profile's nominal design condition.
- Local Reynolds numbers use $\rho=1.2\ \text{kg}/\text{m}^3$, $\mu=1.81\times10^{-5}\ \text{Pa}\,\text{s}$ (air near $20^\circ\text{C}$), and the D3 chord and mean relative speed. NeuralFoil uses the large model and an incidence sweep from $-5^\circ$ to $15^\circ$ in $1^\circ$ steps; the design incidence is interpolated at $C_L=0.85$.
- Stagger is calculated as $\xi=\beta_m-\alpha_d$ using the D3 mean flow angle and the fixed profile's calculated design incidence.
- The D4 NeuralFoil results are two-dimensional surrogate-model estimates. They do not include full three-dimensional blade effects, tip clearance, blade-surface boundary layers, installation effects, or experimental validation.
- The NACA 65(1)-212 comparison uses a reference polar at $Re=500{,}000$ because the notebook does not specify Reynolds number. It is an approximate comparison; the NACA 65-410 D4 stations operate at approximately $70{,}000$–$73{,}000$.

# 4. CFD

The CFD part of the project will consist in two main parts, the first where a 2D cascade simulation of the chosen airfoil will be run, and a second where a full simulation of the axial fan will take place.

# 4.1 2D cascade simulation

## 1. CAD description of 2D for mean line analysis

### 1.1 Purpose and approach

The mean line analysis carried out in the Design module reduces the axial fan to a single representative blade section, for which the velocity triangles are computed. To check this preliminary design numerically, the CFD study reproduces the same simplification: a 2D blade-to-blade cascade simulation at the root mean square (RMS) radius of the blade.

The RMS radius is defined as

$$
r_{RMS} = \sqrt{\frac{r_h^2 + r_t^2}{2}}
= \sqrt{\frac{0.126^2 + 0.315^2}{2}}
\approx 0.2399 \text{ m}
$$

where $r_h$ is the hub radius and $r_t$ is the tip radius. This is the same definition used in the mean line analysis for the Design part, so both studies refer to the same blade section.

The objective of the simulation is to verify that the blade section previously designed reproduces the flow turning, the pressure rise and the losses predicted by the mean line analysis. Since the cascade is simulated in 2D, three-dimensional effects (hub and tip leakage, radial flow, secondary flows) are not captured and will be discussed when comparing the results.

### 1.2 Cascade concept

The 2D model is obtained by cutting the blade row with a cylindrical surface of radius $r_{RMS}$, coaxial with the fan axis, and unrolling this surface onto a plane. The result is an infinite row of identical airfoils, equally spaced in the tangential direction. Since the flow is assumed to be identical in every blade passage, only one blade passage is modelled, with periodic boundary conditions on the lateral boundaries to represent the neighbouring blades.

The simulation is carried out in the frame of reference of the blade, so the blade is stationary and the inlet flow is the relative flow ($W_1$, $\beta_1$) obtained from the velocity triangles of the mean line analysis.

A cascade is used instead of an isolated airfoil because it imposes the actual blade spacing and the periodicity of the flow, which determine the flow turning and the pressure rise predicted by the mean line analysis. The solidity of this fan is low ($\sigma \approx 0.2$), so the interaction between neighbouring blades is weak and the cascade behaves close to an isolated airfoil. The periodic cascade is still the appropriate model because it keeps the blade pitch and the flow angles consistent with the mean line analysis.

### 1.3 Input data from the design

The geometry of the model is fully defined by the following parameters, taken from the Design module:

| Parameter | Symbol | Value |
|---|---|---|
| Fan tip diameter | $D_t$ | 630 mm |
| Hub radius | $r_h$ | 126 mm |
| Tip radius | $r_t$ | 315 mm |
| RMS radius | $r_{RMS}$ | 239.9 mm |
| Number of blades | $Z$ | 10 |
| Blade pitch | $s = 2\pi r_{RMS}/Z$ | 150.7 mm |
| Chord | $c$ | 28.3 mm |
| Solidity | $\sigma = c/s$ | 0.188 |
| Stagger angle | $\xi$ | 57.5° |
| Inlet relative flow angle | $\beta_1$ | 62.85° |
| Outlet relative flow angle | $\beta_2$ | 60.60° |
| Incidence angle | $i = \beta_1 - \xi$ | 5.4° |
| Airfoil | – | NACA 65-410 |

### 1.4 Computational domain

The domain is a single blade passage defined in a 2D plane $(x, y)$, where $x$ is the axial direction and $y$ the tangential direction (the unrolled blade-to-blade direction). The sign of $y$ is chosen so that the relative inlet velocity has a positive $y$ component. The domain is composed of:

- **Airfoil:** a single NACA 65-410 profile with chord $c = 28.3$ mm, rotated by the stagger angle $\xi = 57.5^\circ$ with respect to the axial direction. The axial projection of the chord is $c\cos\xi = 15.2$ mm and its tangential projection is $c\sin\xi = 23.9$ mm. The leading edge is placed at $x = 0$, and the profile is centred in $y$ so that the middle of the chord is at $y = 0$.
- **Inlet boundary:** a plane perpendicular to the axial direction, located a distance $L_{in} = 5c = 141.5$ mm upstream of the leading edge.
- **Outlet boundary:** a plane perpendicular to the axial direction, located a distance $L_{out} = 10c = 283$ mm downstream of the trailing edge. This distance lets the wake develop and keeps the outlet condition away from the airfoil and from the plane where the outlet flow angle is measured.
- **Lateral boundaries (top and bottom):** two boundaries parallel to the axial direction at $y = \pm s/2 = \pm 75.35$ mm, separated by one pitch. One is a translation of the other by $s$ in $y$, so that periodic conditions can be applied between them.
- **Blade wall:** the airfoil contour, modelled as a no-slip wall.

The total domain therefore measures approximately 440 mm in the axial direction and 150.7 mm in the tangential direction.

The solidity of this fan is low, so the chord is much smaller than the pitch ($s/c \approx 5.3$) and the airfoil occupies only a small part of the passage. For this reason the inlet and outlet distances are expressed as multiples of the chord, and they are larger than the ones usually used for high-solidity cascades.

![2D Cascade Sketch](cfd_data/2d_cascade_sketch.png)

## 2. Mesh description

### 2.1 Strategy and mesh type

The mesh follows the strategy used in the airfoil cascade case of the course (C3), adapted to the dimensions of this fan. A hex-dominant parametric mesh is generated in SimScale from a structured background mesh, which is then refined by levels (each level halves the cell size) in three regions: the area around the airfoil and the wake, the airfoil surface, and the boundary layer. All sizes are scaled with the chord, so the resolution relative to the airfoil is the same as in the reference case.

The Reynolds number based on the chord and the relative inlet velocity is

$$
Re_c = \frac{W_1\, c}{\nu}
= \frac{39.5 \times 0.0283}{1.5\cdot10^{-5}}
\approx 7.5\cdot10^{4}
$$

which is low. The boundary layer is therefore fully resolved down to the wall ($y^+\approx 1$) instead of using wall functions, so the mesh is also valid for low-Reynolds turbulence models.

### 2.2 Background mesh

The background box coincides with the computational domain of Section 1.4, with leading edge at $x=0$:

| | Min | Max |
|---|---|---|
| $x$ (m) | −0.1415 | 0.2982 |
| $y$ (m) | −0.07535 | 0.07535 |
| $z$ (m) | 0 | 0.0283 |

The discretization is 79 × 27 × 1, giving a base cell of approximately 5.6 mm in every direction. The thickness in the $z$ direction, $b = 28.3$ mm, is one base cell, and it is the same value used to compute the volumetric flow rate $Q = c_x\, b\, s$ in the post-processing. The material point is placed in the fluid region, upstream of the airfoil and inside the background box.

The lateral boundaries are exactly at $y=\pm s/2$, so that the meshes of both periodic patches match.

### 2.3 Refinement regions

| Region | Definition | Level | Cell size |
|---|---|---|---|
| Refinement box | $x\in[-0.03,\,0.16]$ m, $y\in[-0.07535,\,0.07535]$ m, $z\in[0,\,0.0283]$ m | 2 | ≈ 1.4 mm ($c/20$) |
| Airfoil surface | Wall of the airfoil | 4 – 4 | ≈ 0.35 mm ($c/80$) |

The refinement box extends from about one chord upstream of the leading edge to about five chords downstream of the trailing edge. In the tangential direction it covers the whole pitch, because the wake leaves the blade at about 60° from the axial direction and crosses the periodic boundaries after a short distance. The plane where the outlet flow angle $\beta_2$ is measured (about $0.3c$ downstream of the trailing edge) is inside this box.

#### 2.4 Boundary layer mesh

The first cell height is estimated from a flat-plate skin friction correlation at $Re_c$:

$$
C_f \approx 0.058\, Re_c^{-0.2} \approx 6.2\cdot10^{-3}
$$

$$
\tau_w = \tfrac12 \rho W_1^2 C_f \approx 5.8\ \text{Pa}
$$

$$
u_\tau = \sqrt{\tau_w/\rho} \approx 2.2\ \text{m/s}
$$

$$
y_1 = \frac{y^+\,\nu}{u_\tau}
\approx 6.8\ \mu\text{m}\cdot y^+
$$

The boundary layer thickness at the trailing edge is estimated as $\delta \approx 0.37\,c\,Re_c^{-0.2} \approx 1.1$ mm for a turbulent boundary layer, and about 0.5 mm if it stays laminar.

The wall treatment depends on $y^+$: wall functions require $30 < y^+ < 300$, whereas a low-Reynolds treatment requires the first cell to lie in the viscous sublayer, $y^+ \lesssim 5$. Because of the low Reynolds number of the cascade, the boundary layer is only about 1 mm thick, and a wall-function mesh would place the first cell in a significant part of it. The boundary layer is therefore resolved down to the wall, with the target

$$
y^+ < 5
$$

on the whole airfoil surface, using a low-Reynolds wall treatment (no wall functions).

The prismatic layers are defined as:

| Parameter | Value |
| :--- | :--- |
| Number of layers | 10 |
| Expansion ratio | 1.2 |
| Final layer thickness | 0.5 |
| Target $y^+$ | < 5 |

The total thickness of the layers is of the same order as the estimated boundary layer thickness, and the last layer has a size similar to the surface cells, so the transition to the core mesh is smooth.

### 2.5 Resulting mesh

The resulting mesh has about 87.800 cells.

![Mesh](cfd_data/mesh.png)

![Mesh detail](cfd_data/mesh_refinement.png)

## 3. Boundary conditions

### 3.1 Flow model and reference frame

The simulation is a steady, incompressible flow of air, solved in the frame of reference of the blade. The blade is therefore stationary, and the inlet velocity is the relative velocity $\mathbf{W}_1$ obtained from the velocity triangle of the mean line analysis. The flow is incompressible because the Mach number is low ($W_1/a \approx 0.12$). The 2D cascade is a planar model, so the rotation of the fan does not add Coriolis or centrifugal terms to the equations.

The fluid properties are those used in the Design module:

| Property | Value |
| :--- | :--- |
| Density $\rho$ | 1.2 kg/m³ |
| Kinematic viscosity $\nu$ | $1.5\cdot10^{-5}$ m²/s |

### 3.2 Inlet velocity

The inlet velocity has the axial component $c_x$ and the tangential component $U_m$ (the relative velocity of the incoming air in the blade frame, with no inlet swirl):

$$
\mathbf{W}_1 = (c_x,\, U_m,\, 0) = (18.03,\, 35.17,\, 0)\ \text{m/s}
$$

$$
|\mathbf{W}_1| = \sqrt{c_x^2 + U_m^2} = 39.5\ \text{m/s}
$$

$$
\beta_1 = \tan^{-1}\!\left(\frac{U_m}{c_x}\right) = 62.85^\circ
$$

The angle $\beta_1$ is measured from the axial direction, so with the stagger angle of $57.5^\circ$ the incidence on the blade is $i = \beta_1 - \xi \approx 5.4^\circ$.

### 3.3 Turbulence at the inlet

The turbulence model is $k$-$\omega$ SST. Its inlet values are defined by the turbulence intensity and the viscosity ratio:

| Quantity | Value |
| :--- | :--- |
| Turbulence intensity $Tu$ | 2 % |
| Turbulent kinetic energy $k = \tfrac32 (Tu\,\|\mathbf{W}_1\|)^2$ | ≈ 0.94 m²/s² |
| Viscosity ratio $\nu_t/\nu$ | 10 |
| Specific dissipation rate $\omega = k/\nu_t$ | ≈ 6.2·10³ s⁻¹ |

These values are assumed, since the real inlet turbulence of the fan is not known. At the Reynolds number of this case ($Re_c\approx7.5\cdot10^{4}$) the boundary layer may be partly laminar, so the inlet turbulence can influence the result.

### 3.4 Outlet pressure

A **static pressure outlet** is imposed at the outlet plane:

$$
p_{out} = 0\ \text{Pa (gauge)}
$$

The pressure rise through the cascade is obtained as the difference between this value and the average static pressure at the inlet patch, which is measured with a monitor. For the mean line analysis, the expected value is

$$
\Delta p_s \approx \tfrac12\rho\,(W_1^2 - W_2^2) \approx 128\ \text{Pa}
$$

$$
W_2 = \frac{c_x}{\cos\beta_2}\approx 36.7\ \text{m/s}
$$

which agrees with the static pressure rise estimated in D1 (127.8 Pa). The average inlet pressure is therefore expected to be about $-128$ Pa.

### 3.5 Periodic boundaries

The patches at $y=\pm s/2$ are periodic, with a translation of one pitch $s = 150.7$ mm in the $y$ direction. The solution is forced to be identical on both patches, which reproduces the infinite row of blades. Both patches must have matching meshes, which is guaranteed by the defined mesh.

### 3.6 Airfoil wall

The airfoil surface is a no-slip wall. Since the boundary layer is resolved down to the wall ($y^+\approx1$, Section 2.4), no wall functions are used, and the wall treatment is of low-Reynolds type. If the monitored $y^+$ is out of range, the layers are adjusted as explained in Section 2.4.

### 3.7 Lateral faces in the $z$ direction

The two faces normal to $z$ are symmetry planes, which makes the extruded domain behave as a 2D case, as in the isolated airfoil case of the course.

### 3.8 Summary

| Boundary | Location | Condition | Value |
| :--- | :--- | :--- | :--- |
| Inlet | $x = -5c$ | Velocity inlet | $\mathbf{W}_1=(18.03,\,35.17,\,0)$ m/s |
| Outlet | $x = c_x + 10c$ | Static pressure outlet | $p = 0$ Pa |
| Top / bottom | $y=\pm s/2$ | Periodic | translation $s = 150.7$ mm |
| Airfoil | Blade contour | No-slip wall | no wall function ($y^+\approx1$) |
| Front / back | $z = 0$, $z = b$ | Symmetry | – |

The initial conditions are the inlet values for velocity, $k$ and $\omega$, and $p=0$ for pressure. Monitors are defined for the forces on the airfoil, for $y^+$, and for the average pressure at the inlet patch. These are the quantities needed in the post-processing.

## 4. Simulation results

### 4.1 Simulation set-up

The simulation was run at the design point of the mean line analysis ($\mathbf{W}_1=(18.03,\,35.17,\,0)$ m/s, $p_{out}=0$ Pa) with the mesh of Section 2 and the boundary conditions of Section 3. The airfoil used is the NACA 65-410, with chord $c = 28.3$ mm and stagger angle $\xi=57.5^\circ$. The depth of the domain is $b = 28.3$ mm, so the volumetric flow rate through one blade passage is $Q = c_x\,b\,s = 0.0768$ m³/s.

![Simultaion results](cfd_data/2D_cascade_sim_results.png)

### 4.2 Outlet flow angle

The outlet relative flow angle $\beta_2$ was obtained from the velocity profiles along a line located at $0.3c\approx 8.5$ mm downstream of the trailing edge, covering the whole pitch. The mass-weighted averages are

$$
\overline{W_{2x}}=\frac{\int W_{2x}^2\,dy}{\int W_{2x}\,dy},\qquad
\overline{W_{2y}}=\frac{\int W_{2y}W_{2x}\,dy}{\int W_{2x}\,dy},\qquad
\tan\beta_2=\frac{\overline{W_{2y}}}{\overline{W_{2x}}}
$$

and give $\overline{W_{2x}}=18.05$ m/s, $\overline{W_{2y}}=32.14$ m/s and

$$
\beta_2 = 60.68^\circ
$$

The axial velocity agrees with the inlet value $c_x=18.03$ m/s within 0.1%, which confirms mass conservation between the inlet and the measuring line. The flow turning is therefore $\epsilon=\beta_1-\beta_2=2.18^\circ$, against $2.26^\circ$ predicted by the mean line analysis. The corresponding absolute tangential velocity at the outlet is $c_{\theta2}=U_m-\overline{W_{2y}}=3.03$ m/s, against 3.17 m/s in D1.

As an independent check, the tangential momentum balance $F_y=\dot m\,(W_{y1}-W_{y2})$, with $\dot m=\rho Q=0.0922$ kg/s, gives $\overline{W_{2y}}=32.02$ m/s from the simulated $F_y$ and therefore $\beta_2\approx60.58^\circ$, within $0.1^\circ$ of the value obtained from the velocity profile.

### 4.3 Forces, pressure rise and cascade coefficients

The mean forces on the airfoil (per blade, with depth $b=28.3$ mm) are $F_x=-0.49$ N and $F_y=0.29$ N. The average static pressure at the inlet patch is $p_{in}=-112.98$ Pa, so the static pressure rise through the cascade is $\Delta p_s = 112.98$ Pa (since $p_{out}=0$). The axial momentum balance, $F_x=-\Delta p_s\,b\,s=-0.48$ N, agrees with the simulated $F_x$ within 2%, which confirms the pressure measurement.

The cascade coefficients, computed following Lewis, are summarized below together with the mean line values for the mean radius station.

| Quantity | Mean line analysis | CFD | Difference |
| :--- | ---: | ---: | ---: |
| Outlet flow angle $\beta_2$ | 60.60° | 60.68° | +0.08° |
| Flow turning $\epsilon$ | 2.26° | 2.18° | −3.5% |
| Outlet swirl $c_{\theta2}$ | 3.17 m/s | 3.03 m/s | −4.4% |
| Tangential force $F_y$ | 0.29 N | 0.29 N | ≈ 0% |
| Static pressure rise $\Delta p_s$ | 127.8 Pa | 113.0 Pa | −11.6% |
| Total pressure rise $\Delta p_0$ | 133.8 Pa | 118.5 Pa | −11.4% |
| Lift coefficient $C_L$ | 0.85 | 0.816 | −4.0% |
| Drag coefficient $C_D$ | 0.02 (assumed) | 0.033 | +65% |
| Diffusion factor $DF$ | 0.285 | 0.275 | −3.5% |
| Cascade efficiency $\eta$ | – | 0.85 | – |

The expected $F_y$ of the mean line analysis is computed as $\dot m\,c_{\theta2}$, and the CFD total pressure rise as $\Delta p_0=\Delta p_s+\tfrac12\rho c_{\theta2}^2$ (no inlet swirl and equal axial velocities).

### 4.4 Discussion

**Pressure rise.** The static pressure rise is 11.6% lower than the 127.8 Pa estimated in the design. This difference is expected, because the design value comes from Euler's equation with the swirl of the design and does not include any loss.

**Drag and losses.** The drag coefficient (0.033) is 65% higher than the 0.02 assumed in D2 and D3. The low Reynolds number ($Re_c\approx7.5\cdot10^4$) makes the boundary layer prone to laminar separation and transition, which the typical value used in the mean line analysis does not take into account. 

**Efficiency.** The efficiency of the cascade, $\eta=P_H/P_m=8.68/10.21=0.85$, with $P_H=\Delta p_s Q$ and $P_m=U_mF_y$, is a static efficiency. About 0.4 W of the 1.5 W of difference is the kinetic energy of the outlet swirl, which is not recovered as static pressure, and the rest is dissipated by the viscous losses. Note that $F_y$ is known with only two significant digits, so the efficiency is between about 0.84 and 0.88. This value is not comparable with the 35.5% of the reference fan, which is an overall static efficiency that includes motor, three-dimensional and tip-clearance losses, whereas the 2D cascade only includes the profile losses.

**Limitations.** The simulation is 2D, so the effects of the hub and tip, the radial flow and the secondary flows are not included, and the study is carried out at one radius and one flow rate.

### 4.5 Conclusions of the preliminary simulation

The 2D cascade simulation confirms the main results of the mean line analysis: the flow turning ($\epsilon=2.18^\circ$ against $2.26^\circ$) and the tangential force agree within a few percent, and the blade works far from stall ($DF=0.275$). The main difference is the static pressure rise, 11.6% lower than predicted, which is explained by the losses neglected in the mean line analysis and by a slightly lower swirl.


# 4.2 Simulation of the axial fan

## 1. CAD description

### 1.1 Purpose and approach

The 2D cascade of Section 4.1 reproduces a single blade section. The 3D simulation includes the whole fan: the ten blades, the hub, the shroud and the inlet and outlet ducts. This allows the CFD to predict the complete performance curve of the fan, including the three-dimensional effects that the cascade ignores (tip leakage, hub and shroud boundary layers, radial flow and secondary flows).

The blade is generated by lofting the profile sections defined in the Design module (D4), the fluid domain is created by revolving a sketch around the fan axis, and the blades are subtracted from it. SimScale does not support periodic boundary conditions, so the full 360° fan is modelled and the rotation is represented with a rotating zone (MRF).

The fan axis is the $x$ axis, with the flow in the $+x$ direction. The $y$ and $z$ directions are tangential/radial, so that the torque of the rotor is read directly as the moment about $x$.

### 1.2 Blade geometry

The blade is built from the five stations of D4, using the standard NACA 65-410 profile scaled to the local chord and rotated by the local stagger angle:

| Station | Radius (mm) | Chord (mm) | Stagger $\xi$ (°) |
|:---|---:|---:|---:|
| Hub | 126.0 | 46.4 | 34.54 |
| 25 % span | 173.3 | 37.1 | 46.10 |
| Mean radius | 239.9 | 28.3 | 55.71 |
| 75 % span | 267.8 | 25.6 | 58.45 |
| Tip | 315.0 | 21.9 | 62.08 |

The quarter-chord points of the five sections are placed on a common radial stacking line, as in D4. The number of blades is $Z=10$, equally spaced every $36^\circ$ with a circular pattern.

The main modelling decisions are the following:

- **Trailing edge.** The sharp trailing edge of the NACA 65-410 would force extremely small cells, so the last 0.5 mm of the chord is cut off in every section, creating a small truncated trailing edge to facilitate meshing.
- **Blade root.** The sections are planar, so their corners lie at a larger radius than the section centre. To avoid a thin slit between the root and the hub, the loft starts from an extra section, a copy of the hub section placed at $r=115$ mm, inside the hub. The part of the blade below the hub surface disappears in the Boolean subtraction.
- **Blade tip.** The loft ends with an extra copy of the tip section at $r=320$ mm, and the blade is trimmed with a cylinder of radius $r_t=315$ mm. The tip face is then a cylindrical surface, which gives a uniform clearance to the shroud.

The tip clearance is $g = 2$ mm, so the shroud radius is $r_s = r_t + g = 317$ mm. The clearance is 0.32 % of the tip diameter and 1.1 % of the blade span, but about 9 % of the tip chord (21.9 mm), so tip leakage is expected to be noticeable.

![Fan blades](cfd_data/fan_blades.png)

### 1.3 Fluid domain

The fluid domain is a body of revolution around the $x$ axis, with the rotor stacking plane at $x=0$. It is made of:

- **Inlet plenum.** A cylinder of radius 950 mm, from $x=-800$ mm to $x=-300$ mm. Its large circular face at $x=-800$ mm is the inlet of the domain. The inlet of the duct has a rounded edge (bellmouth) of radius 60 mm, to avoid flow separation at the entrance.
- **Upstream duct.** A cylindrical duct of radius $r_s=317$ mm from $x=-300$ mm ($\approx 0.5D$) to the rotor.
- **Downstream duct.** The same duct continues to the outlet at $x=1260$ mm ($=2D$). This distance lets the swirl and the wake of the rotor develop and keeps the outlet away from the blades. The outlet is a circular face of radius 317 mm and area $A_2=\pi r_s^2 = 0.316$ m².
- **Hub.** A body of revolution of radius $r_h=126$ mm, featuring spherical end caps at both the inlet and outlet. The inlet consists of a spherical nose with a semi-axis of 126 mm, extending from $x=-176$ to $x=-50$ mm. The central cylindrical section extends up to $x=300$ mm, followed by a spherical tail end. The spherical geometry at both ends provides a smooth transition between the hub and the surrounding flow. The supporting struts and the motor are not modelled.

The ten blades are then subtracted from the fluid volume, which leaves a single connected fluid body. The assembly is imported into SimScale directly from Onshape.

### 1.4 Rotating zone

The rotating zone is a cylinder generated in the CAD app of SimScale, coaxial with the fan axis. It spans $x\in[-60,\,80]$ mm and has a radius of 315 mm. It encloses the ten blades, whose axial extent is approximately between $x=-10$ mm and $x=30$ mm, with a margin of about one axial chord (the largest is 38 mm, at the hub) on each side.

The rotating zone turns at $N=1400$ rpm ($\omega = 146.6$ rad/s), which corresponds to the blade speed $U_m=35.17$ m/s at the RMS radius used in the design. The blades and the part of the hub inside the zone rotate with it, whereas the shroud is a stationary wall in the absolute frame.

### 1.5 Summary

| Parameter | Value |
|:---|:---|
| Tip / hub radius | 315 / 126 mm |
| Shroud radius, tip clearance | 317 mm, 2 mm |
| Blades, airfoil | 10, NACA 65-410 (trailing edge cut at 0.5 mm of the chord) |
| Plenum | $R=950$ mm, $x\in[-800,-300]$ mm |
| Duct | $R=317$ mm, $x\in[-300,\,1260]$ mm |
| Hub | Cylinder with spherical inlet and outlet |
| Rotating zone | $R=317$ mm, $x\in[-60,\,80]$ mm, 1400 rpm |
| Inlet / outlet faces | $x=-800$ mm ($R=950$ mm) / $x=1260$ mm ($R=317$ mm) |

![Fan cad design](cfd_data/fan_cad_design.png)

## 2. Mesh description

### 2.1 Strategy and mesh type

The 3D geometry has small gaps (2 mm tip clearance) and thin trailing edges (0.5 mm), so the parametric hex-dominant mesher used in the 2D cascade is not suitable. The standard mesher of SimScale is used: an unstructured hex-dominant mesh with local surface refinement. The full 360° fan is meshed, since SimScale does not support periodic boundary conditions.

The mesh is built with the following criteria:

- The resolution is concentrated on the blades, which determine the torque and the pressure rise, and it is kept coarse in the plenum and in the duct.
- The boundary layer is not resolved down to the wall. Instead, wall functions are used, with the target $30 < y^+ < 100$ on the blades.
- The mesh is intentionally moderate, because the performance curve requires several simulations (one for each outlet pressure) and all of them reuse the same mesh.

### 2.2 Refinement

| Region | Definition | Refinement |
|:---|:---|:---|
| Global mesh | Plenum, ducts, hub and shroud | Standard mesher, fineness 4 |
| Blade surface | Pressure and suction sides of the ten blades | Surface refinement, fineness 6 ||

The resulting mesh has about 758,000 cells.

### 2.3 Wall treatment and target \(y^+\)

The flow around the blades has a low Reynolds number, $Re_c \approx 7 \cdot 10^4$, so the boundary layer is only about 1 mm thick. A mesh that resolves it down to the wall ($y^+ < 5$) would need prismatic layers with a first cell of a few tens of microns on the ten blades, and this would increase the number of cells considerably and, with it, the time of each simulation. With a performance curve of at least six operating points and a limited time, this was not affordable.

The alternative is to use the $k$-$\omega$ SST model with wall functions. These require the first cell centre to be in the log-law region, approximately $30 < y^+ < 100$ (the range valid for wall functions extends up to about 300, but the lower part avoids the buffer layer). With the flat-plate correlation used in 2D, $y_1 \approx 6$–$11\ \mu\text{m}$ per unit of $y^+$ along the span, so $y^+ = 50$ corresponds to a wall distance of about 0.3–0.6 mm, which is of the order of the surface cell size of the blades.

The $y^+$ obtained on the blades confirms this choice:

- On most of the blade surface, $y^+ \approx 50$, with a gradient towards the edges of the blade, where it decreases to values close to 0.
- At the leading and trailing edges, $y^+$ exceeds 100. These are small regions, with a stagnation point and a thin truncated edge respectively.
- On the hub, $y^+$ is about 50 near the inlet and rises to about 150 towards the outlet. This is still inside the range of wall functions and the hub does not determine the performance of the rotor, so it was not refined.

### 2.4 Limitations of the mesh

The wall functions assume a fully turbulent, attached boundary layer, whereas at $Re_c \approx 7 \cdot 10^4$ the boundary layer of the blade may be partly laminar and prone to separation. Therefore:

- The flow rate, the total pressure rise and the torque are expected to be acceptable and to show the right trend, since they are determined mainly by the flow turning and by the loading of the blade.
- The drag, and therefore the efficiency, are less reliable. They cannot be compared directly with the 2D cascade, which was resolved down to the wall $(y^+ < 5)$, and this is considered in the discussion of the results.
- Regions where $y^+$ falls to 0 (low wall shear, possible separation) and the edges, where it exceeds 100, are not resolved accurately.

### 2.5 Resulting mesh

![Fan mesh](cfd_data/fan_mesh.png)

## 3. Boundary conditions and simulation procedure

### 3.1 Flow model and reference frame

The simulation is a steady, incompressible flow of air, solved with the Multiple Reference Frame (MRF) approach. The rotating zone turns at $N=1400$ rpm around the $x$ axis and the rest of the domain is stationary. The flow is incompressible because the Mach number is low (tip speed $U_t=\omega r_t=46.2$ m/s). The turbulence model is $k$-$\omega$ SST with wall functions.

The MRF approach freezes the position of the rotor with respect to the stationary parts and solves the flow in the rotating frame, so it gives a steady-state average of the real flow. This is appropriate for a fan without guide vanes or struts, where the stationary parts are axisymmetric, and it is much cheaper than a transient sliding-mesh simulation. The fluid properties are the same as in the Design module and in the 2D cascade:

| Property | Value |
| :--- | :--- |
| Density $\rho$ | 1.2 kg/m³ |
| Kinematic viscosity $\nu$ | $1.5\cdot10^{-5}$ m²/s |

### 3.2 Pressure-driven boundary conditions

The flow is pressure driven: the flow rate is a result of the simulation, not an input. Each simulation gives one operating point of the fan for a given pressure imposed at the outlet.

- **Inlet** (large circular face of the plenum, $x=-800$ mm): total pressure $p_{0,1}=0$ Pa. The air enters from a quiescent environment, with no swirl.
- **Outlet** (circular face of the duct, $x=1260$ mm, $R=317$ mm): static pressure $p_2$, which is the variable of the performance curve. The first run is $p_2=0$ Pa (free delivery), and in the following runs it is increased to represent a higher system resistance.

With these conditions, the total pressure rise of the fan is $\Delta p_0=\overline{p_{0,2}}-p_{0,1}=\overline{p_{0,2}}$ and the static pressure rise is $\Delta p_s=p_2-p_{0,1}=p_2$.

### 3.3 Turbulence at the inlet

The inlet values of $k$ and $\omega$ are defined by the turbulence intensity and the viscosity ratio, with the same criteria as in the 2D cascade and with the design axial velocity $c_x=18.03$ m/s as reference:

| Quantity | Value |
| :--- | :--- |
| Turbulence intensity $Tu$ | 2 % |
| Turbulent kinetic energy $k=\frac{3}{2}(Tu\cdot c_x)^2$ | $\approx 0.195$ m²/s² |
| Viscosity ratio $\nu_t/\nu$ | 10 |
| Specific dissipation rate $\omega=k/\nu_t$ | $\approx 1.3\cdot10^3$ s⁻¹ |

### 3.4 Walls and rotating zone

| Surface | Condition |
| :--- | :--- |
| Blades (10) | No-slip wall, rotating with the MRF zone, wall functions |
| Hub (inside the rotating zone) | No-slip wall, rotating with the MRF zone, wall functions |
| Hub (outside the zone: nose and tail cone) | No-slip wall, stationary (axisymmetric, so rotating or not has no effect) |
| Shroud and duct | No-slip wall, stationary in the absolute frame, wall functions |
| Plenum walls | No-slip wall, stationary |

The shroud crosses the rotating zone, so it must be defined as a non-rotating wall in the absolute frame. Otherwise the code would treat it as a wall moving with the blades, and the tip clearance would be modelled as a rotating casing. The sense of rotation is [$+x$ / $-x$ rule: positive rotation about the $x$ axis], chosen so that the blades push the air towards the outlet. This is checked with the first run: at $p_2=0$ Pa the simulation must give $Q>0$ and $\Delta p_0>0$.

### 3.5 Initial conditions, numerics and monitors

The initial conditions are $p=0$ Pa, zero velocity in the domain and the inlet values for $k$ and $\omega$.

The following quantities are monitored, which are the ones needed in the post-processing:

- Forces and moments on the rotor faces (blades and rotating hub), computed about the origin. The torque about the $x$ axis, $M_x$, gives the mechanical power $P_m=|M_x|\cdot\omega$.
- Area average of the total pressure and of the axial velocity at the outlet face (to obtain $\Delta p_0$ and $Q$), and area average at the inlet face.
- Field calculations: $y^+$ and total pressure.

### 3.6 Procedure to obtain the performance curve

The mesh is generated once and reused in all the runs, so that the only difference between two points is the outlet pressure.

1. Run the free-delivery point, $p_2=0$ Pa, and check that the simulation has converged: residuals have dropped, and the torque and the averages at the inlet and outlet are stable over the last iterations. If they still oscillate, more iterations are run.

2. Duplicate the simulation, keeping the mesh, and change only the static pressure at the outlet. The following values are used, concentrated around the expected design point:

   | Run | $p_2$ (Pa) |
   | :--- | ---: |
   | `p0` | 0 (free delivery) |
   | `p50` | 50 |
   | `p100` | 100 |
   | `p150` | 150 |
   | `p200` | 200 |

   The mean line analysis predicts $\Delta p_s\approx127.8$ Pa at the design flow rate, and the 2D cascade gave an 11 % lower value, so the design point is expected between 110 and 130 Pa. If the flow rate drops very fast or the simulation does not converge for high $p_2$, the fan is close to stall, and intermediate points are added instead of going further.

3. For each run, the CSV files with the forces and moments and with the outlet averages (axial velocity and total pressure) are downloaded.

4. For each operating point, the following quantities are computed:

   $$Q=\overline{c_x}\cdot A_2$$

   $$A_2=\pi R_2^2=\pi(0.317)^2=0.316\ \text{m}^2$$

   $$\Delta p_0=\overline{p_{0,2}},\qquad \Delta p_s=p_2$$

   $$P_m=|M_x|\cdot\omega,\qquad \eta=\frac{Q\cdot\Delta p_0}{P_m}$$

   The total pressure efficiency $\eta$ uses $\Delta p_0$ as in C5. The static efficiency is obtained in the same way with $\Delta p_s$ instead of $\Delta p_0$. The difference between both is the kinetic energy of the swirl at the outlet.

5. The performance curves $\Delta p_0(Q)$, $\Delta p_s(Q)$, $P_m(Q)$ and $\eta(Q)$ are plotted, and the best efficiency point (BEP) is identified.

6. The design values of the mean line analysis, $Q=c_x\cdot\pi(r_t^2-r_h^2)=4.72$ m³/s, $\Delta p_s=127.8$ Pa and $\Delta p_0=133.8$ Pa, are located on the curves by interpolation between the two nearest runs.

7. The non-dimensional coefficients $\phi=\overline{c_x}/U_{tip}$ and $\psi=\Delta p_0/(\rho U_{tip}^2)$ are computed, with $U_{tip}=\omega r_t=46.2$ m/s. At the design point $\phi=0.39$ and $\psi=0.052$.

### 3.7 Summary

| Boundary | Location | Condition | Value |
| :--- | :--- | :--- | :--- |
| Inlet | Plenum face, $x=-800$ mm | Total pressure inlet | $p_{0,1}=0$ Pa; $k=0.195$ m²/s², $\omega=1.3\cdot10^3$ s⁻¹ |
| Outlet | Duct face, $x=1260$ mm | Static pressure outlet | $p_2=0$–200 Pa (sweep) |
| Blades and hub in the zone | Rotating zone | No-slip, rotating | $N=1400$ rpm, wall functions |
| Shroud and duct | Fixed walls | No-slip, stationary (absolute frame) | Wall functions |
| Rotating zone | $R=327$ mm, $x\in[-60,\,80]$ mm | MRF | 1400 rpm around the $x$ axis |

## 4. Simulation results

### 4.1 Simulation set-up

The simulations were run with the mesh of Section 2 (about 758,000 cells), the boundary conditions of Section 3 and a rotating speed of $N=1400$ rpm ($\omega=146.6$ rad/s). Five operating points were obtained by changing only the static pressure imposed at the outlet, $p_2=0,\,50,\,100,\,150$ and $200$ Pa, with total pressure $p_{0,1}=0$ at the inlet.

For each run, the flow rate, the total pressure rise and the mechanical power are computed:

$$
Q=\overline{c_x}\,A_2,\qquad
\Delta p_0=\overline{p_{0,2}},\qquad
\Delta p_s=p_2,\qquad
P_m=|M_x|\,\omega,\qquad
\eta=\frac{Q\,\Delta p_0}{P_m}
$$

with $A_2=\pi R_2^2=0.316$ m² the outlet area. The static efficiency is $\eta_s=Q\,\Delta p_s/P_m$.

### 4.2 Operating points

| $p_2$ (Pa) | $Q$ (m³/s) | $\Delta p_0$ (Pa) | $\Delta p_s$ (Pa) | $M_x$ (N·m) | $P_m$ (W) | $\eta$ | $\eta_s$ |
| ---------: | ---------: | ----------------: | ----------------: | ----------: | --------: | -----: | -------: |
| 0   | 2.786 | 64.3  | 0   | −5.98 | 877  | 0.204 | 0 |
| 50  | 2.039 | 92.1  | 50  | −5.81 | 852  | 0.220 | 0.120 |
| 100 | 1.131 | 120.0 | 100 | −5.84 | 857  | 0.158 | 0.132 |
| 150 | 0.155 | 151.3 | 150 | −6.14 | 901  | 0.026 | 0.026 |
| 200 | 0     | 200.0 | 200 | −7.17 | 1051 | 0     | 0 |

The torque is negative because the air exerts on the blades a moment opposite to the rotation, so the absolute value is used for the power. The non-dimensional coefficients are computed with $U_{tip}=\omega r_t=46.2$ m/s and the axial velocity based on the rotor annulus, $c_x=Q/\pi(r_t^2-r_h^2)$, so that they are comparable with the design ($\phi=0.39$, $\psi=0.052$):

| $p_2$ (Pa) | $\phi$ | $\psi$ |
| ---------: | -----: | -----: |
| 0   | 0.230 | 0.025 |
| 50  | 0.169 | 0.036 |
| 100 | 0.094 | 0.047 |
| 150 | 0.013 | 0.059 |
| 200 | 0     | 0.078 |

![Fan mesh](cfd_data/fan_curves/otuput.png)

### 4.3 Performance curves

The total pressure rise decreases monotonically with the flow rate, from 151 Pa at $Q=0.16$ m³/s to 64 Pa at $Q=2.79$ m³/s. The mechanical power has a flat minimum around the best efficiency point (BEP) and increases towards both ends of the curve. The torque is almost constant, 5.8–6.1 N·m, between free delivery and $p_2=100$ Pa, and it rises clearly at the two highest pressures.

The BEP is at $Q=2.04$ m³/s, with $\Delta p_0=92.1$ Pa and $\eta=0.22$ (total-pressure efficiency). The static efficiency is lower and its maximum is displaced towards lower flow rates ($\eta_s=0.13$ at $p_2=100$ Pa), because at higher flow the kinetic energy of the outlet is a larger part of the total pressure.

**Free delivery** ($p_2=0$ Pa) is the first point of the curve. It cannot be the operating point of a real installation, because a real duct or system always has some resistance, and it is the point with the largest flow and the lowest pressure rise.

**Static and total pressure.** The difference between $\Delta p_0$ and $\Delta p_s$ is the dynamic pressure at the outlet. For the mean axial velocity, $\frac{1}{2}\rho(Q/A_2)^2$ is 46.7, 25.0, 7.7 and 0.1 Pa for the runs from 0 to 150 Pa, whereas the difference $\Delta p_0-\Delta p_s$ is 64.3, 42.1, 20.0 and 1.3 Pa. The remaining 12–18 Pa (at the three points with the highest flow) is attributed to the swirl that leaves the rotor and to the non-uniform velocity profile at the outlet. This energy is not recovered as static pressure, since the fan has no guide vanes. It could be partly recovered with outlet guide vanes or a diffuser.

### 4.4 Stall

The flow rate collapses between $p_2=100$ and $150$ Pa (from 1.13 to 0.16 m³/s) and is zero at $p_2=200$ Pa. The fan therefore enters stall at $p_2=200$ Pa, and the point at 150 Pa is already very close to it. The torque rise at these two points is consistent with a blocked rotor, in which the blades work with a large incidence and a large part of the power goes into losses.

At 200 Pa the result is $Q=0$ and $\Delta p_0=p_2$ by construction: with no flow, the total pressure at the outlet equals the imposed static pressure. This point is the shut-off condition imposed by the boundary condition and not a result of the simulation. In addition, a steady MRF simulation is not appropriate near stall, because the real flow in this region is unsteady (separation and rotating stall cells), and a steady solution only gives a time-averaged picture. The two points with the highest pressure are therefore taken as indicative.

### 4.5 Comparison with the mean line analysis and the 2D cascade

| Quantity | Design (D1–D4) | CFD |
| :--- | :--- | :--- |
| Flow rate at $p_2=0$ | 4.72 m³/s | 2.79 m³/s (−41 %) |
| $\Delta p_0$ at the design flow rate | 133.8 Pa | ≈ 0 Pa (linear extrapolation, $Q\approx4.5$ m³/s for $\Delta p_0=0$) |
| Flow rate at $\Delta p_0=133.8$ Pa | 4.72 m³/s | ≈ 0.70 m³/s |
| Design flow coefficient $\phi$ | 0.39 | 0.23 at free delivery, 0.17 at the BEP |
| Mechanical power | ≈ 600–630 W (useful power $\Delta p_s Q$ and Euler estimate at the design point) | 850–880 W at the points with highest flow |
| Torque | ≈ 4.3 N·m | 5.8–6.0 N·m |
| Efficiency | 35.5 % (reference fan, overall static, with motor) | 0.22 total at the BEP, 0.13 static |

The CFD fan does not reach the design flow rate. In the mean line analysis the design point is close to free delivery: at $Q=4.72$ m³/s the dynamic pressure of the outlet is $\frac{1}{2}\rho(Q/A_2)^2\approx134$ Pa, equal to the design total pressure rise, so the design is expected at $p_2\approx0$ Pa. In the CFD, free delivery is reached at 59 % of the design flow rate, with a total pressure rise of 64 Pa.

The flow angle at the RMS radius, computed from the mean axial velocity and the blade speed $U_m=35.2$ m/s, is approximately $73^\circ$ at free delivery, $78^\circ$ at the BEP and $83^\circ$ at $p_2=100$ Pa. With the stagger of $55.7^\circ$, this means an incidence of about 17°, 22° and 27°, against the design value of 6.07°. The blade section works at several times the design incidence at all the points of the curve, which is consistent with the almost constant torque, the low pressure rise and the low efficiency. At the design flow rate, the blade is not loaded as predicted by the mean line analysis.

### 4.6 Discussion and limitations

**Efficiency.** The 22 % total-pressure efficiency at the BEP is much lower than the 0.85 of the 2D cascade, and it is not directly comparable with the 35.5 % of the reference fan, which is an overall static efficiency including the motor. The efficiency of the CFD fan is also penalised by the large incidence described above, by the 2 mm tip clearance (about 9 % of the tip chord), by the boundary layers of the hub and the shroud, and by the secondary flows, which the 2D cascade does not include.

**Mesh and wall treatment.** The mesh (758,000 cells, level 6 surface refinement on the blades) uses wall functions with $y^+\approx50$ on most of the blades, rising above 100 at the leading and trailing edges (Section 2.3). At $Re_c\approx7\cdot10^4$ the boundary layer may be partly laminar and separated, and wall functions assume a turbulent attached layer. For this reason, the pressure rise and the flow rate are considered reliable in trend, whereas the torque, the power and the efficiency have a larger uncertainty. No mesh independence study was done because of the time limit.

**Steady MRF.** The MRF approach gives a steady average of the flow and does not include the interaction between the rotor and the stationary parts, nor the unsteady phenomena at low flow rates (Section 4.4).

**Outlet and swirl.** The outlet is 2 diameters downstream of the rotor, and the average total pressure at the outlet includes the swirl and the wake. The values of $\Delta p_0$ depend on this average, in particular at high flow rate.

**Operating range.** Only five points were computed, and the region of interest between free delivery and the BEP has a coarse resolution. The curve between points is a linear interpolation.

### 4.7 Conclusions of the 3D simulation

The 3D simulation gives a complete performance curve of the fan at 1400 rpm, with a best efficiency point at $Q=2.04$ m³/s, $\Delta p_0=92$ Pa and $\eta=0.22$, and stall at $p_2=200$ Pa. The fan does not reach the design point of the mean line analysis ($Q=4.72$ m³/s, $\Delta p_0=133.8$ Pa): the free-delivery flow is 41 % lower, and at the design total pressure the fan would deliver only about 15 % of the design flow. The blades work at an incidence several times larger than the design one over the whole curve. The results have to be taken as qualitative given the limitations of the mesh and of the steady MRF model.

# 5. Experimentation - Aerodynamic Characterization Test Bench for Wall-Mounted Axial Fans (ISO 5801 / ANSI/AMCA 210)

## Chapter at a glance

| Item | Decision / result |
| :--- | :--- |
| **Standard and configuration** | UNE-EN ISO 5801:2019 [1], installation category A, configuration **A-01**: free inlet, outlet test chamber, multi-nozzle flow meter, auxiliary fan |
| **Specimen** | Project fan: $D = 630\text{ mm}$, $Z = 10$, $N_0 = 1400\text{ rpm}$, $Q_{\text{des}} = 17\,000\text{ m}^3/\text{h}$ (selected commercial reference: SODECA HC-71-6T/H IE3) |
| **Bench** | $2.4 \times 2.4\text{ m}$ chamber, 5 nozzles (31 combinations, $0.16 - 5.6\text{ m}^3/\text{s}$), auxiliary fan $5\text{ m}^3/\text{s}$ at $650\text{ Pa}$ |
| **Measured** | $p_a$, $T_a$, $h$, chamber pressure $p_4$, nozzle $\Delta p$, speed $N$, electrical power $P_e$ (no torque) |
| **Results** | $Q$, $p_{fs}$, $p_f$, $P_u$, $\eta_e$, $\eta_{es}$, $\varphi$, $\psi$ at $N_0$ and $\rho_0 = 1.2\text{ kg/m}^3$ |
| **Uncertainty (OP-A near BEP, datasheet errors, $\approx 95\,\%$)** | $Q$: **1.2 %** (limit 2.0 %), $p_{fs}$: ±0.25 Pa, $\eta_e = 0.625 \pm 0.020$. $p_f$ (2.0 %) and $P_u$ (3.1 %) exceed ISO 5801 Table 13 near the BEP and meet it below about $14\,000\text{ m}^3/\text{h}$ and at the CFD best-efficiency point (5.7) |
| **Open items** | confirm the chamber pressure tap for a fan with swirl; agree the pressure definition with Design (5.9) |

---

## 5.1. Framework and specimen

For wall-mounted axial fans ISO 5801 [1] (technically harmonised with ANSI/AMCA 210 [5]) prescribes **installation category A**, free inlet and free outlet. With category A the standard requires an inlet or an outlet test chamber (§6.2). A **multi-nozzle outlet chamber** is adopted: the fan sits on one wall, the chamber static pressure is the fan outlet static pressure, and a nozzle plate meters the flow. This is configuration **A-01** of ISO 5801 Table 6 (stated as such in the test report, §6.11).

![Figure 1.E](<images/Fan Installation Categories.jpeg>)

_Figure 1:_ Standardized fan installation categories defined in ISO 5801.

### 5.1.1 Fan under test

| Parameter | Symbol | Value |
|---|---|---|
| Impeller diameter | $D$ | 0.630 m |
| Number of blades | $Z$ | 10 |
| Reference rotational speed | $N_0$ | 1400 rpm ($\omega_0 = 146.6$ rad/s) |
| Design flow rate | $Q_{\mathrm{des}}$ | 17 000 m³/h = 4.722 m³/s |
| Estimated electrical input power | $P_e$ | 1700 W |
| Reference air density | $\rho_0$ | 1.2 kg/m³ (ISO 5801 §3.2) |
| Fan outlet area | $A_2=\pi D^2/4$ | 0.3117 m² |
| Blade-passing frequency / tip speed | $BPF$, $U$ | 233 Hz, 46.2 m/s |

### 5.1.2 Pressure definitions and operating points

The Design and CFD modules use the *static pressure rise across the blade row*; the bench measures the ISO 5801 quantities between fan inlet and outlet (§3.32–3.34, §15.1.6–15.1.7). With a free inlet ($p_{\mathrm{tot},1} = p_a$) and an outlet chamber, the chamber gauge pressure **is** the fan static pressure (§8.5), so the bench measures $p_{fs}$ directly and adds the dynamic pressure from the flow rate:

| Quantity | Definition | Obtained from |
|---|---|---|
| Fan static pressure | $p_{fs} = p_4$ | chamber gauge pressure at plane ④ |
| Fan dynamic pressure | $p_{fd} = \tfrac{1}{2}\rho_a\,(Q/A_2)^2$ | flow rate and outlet area |
| Fan pressure | $p_f = p_{fs} + p_{fd}$ | sum (valid for $v_{2,\mathrm{ref}} \le 65\text{ m/s}$) |

| Quantity at $Q_{\mathrm{des}}$ | Design / CFD | ISO 5801 bench |
|---|---|---|
| total pressure rise (with swirl) | $\Delta p_0 = 133.8\text{ Pa}$ | $p_f = p_{fs} + p_{fd}$ |
| static pressure | $\Delta p_s = 127.8\text{ Pa}$ (blade row) | $p_{fs} = 133.8 - 137.7 \approx -4\text{ Pa}$ |

The design flow is therefore a **free-delivery point** ($p_{fs} \approx 0$). The curve is acquired in one direction, from free delivery to shut-off, with 10–12 points (ISO 5801 §12.1, §15): all five nozzles open at free delivery; higher point density around $Q_0 = 17\,000\text{ m}^3/\text{h}$ ($80 - 120\%$) to validate the CFD point; tighter spacing and $\ge 90\text{ s}$ averaging in the transition and stall region ($50 - 80\%\,Q_0$); nozzles progressively sealed towards shut-off.


**Coverage of the project fan.** The 3D CFD of Section 4.2 gives the curve of the project fan at $1400\text{ rpm}$, with its best-efficiency point at $2.04\text{ m}^3/\text{s}$ ($\Delta p_0 = 92\text{ Pa}$). The bench covers the whole curve without modification:

| Quantity | CFD curve | Bench capability | Covered |
|---|---|---|:---:|
| Flow rate | $0 - 2.79\text{ m}^3/\text{s}$ (shut-off to free delivery) | $0.16 - 5.6\text{ m}^3/\text{s}$ with nozzles ($100 \le \Delta p_{\text{noz}} \le 650\text{ Pa}$); below, by throttling | ✓ |
| Static pressure $p_{fs}$ | $0 - 200\text{ Pa}$ | auxiliary fan up to $650\text{ Pa}$; $p_4$ transducer $0-250\text{ Pa}$ | ✓ |
| Power | $0.85 - 1.05\text{ kW}$ (mechanical) | wattmeter range $6\text{ kW}$ | ✓ |

Experiment and CFD are compared on the **total fan pressure** $p_f$, the common quantity (the CFD $\Delta p_0$ also includes the swirl and the wake at the outlet). The uncertainty at the CFD points is estimated in 5.7.3.

---

## 5.2 Relevant variables and equations

| Quantity | Symbol | Unit | Obtained from | Equation |
| :--- | :---: | :---: | :--- | :--- |
| Barometric pressure, air temperature, relative humidity | $P_a$, $T_a$, $h$ | Pa, K, – | measured at the fan inlet | – |
| Water-vapour pressure | $p_v$ | Pa | Buck [9] | $p_v = h\,p_{\text{sat}}$, $\;p_{\text{sat}} = 611.21\,e^{(18.678 - t_a/234.5)\,t_a/(257.14 + t_a)}$ (1) |
| Moist-air density | $\rho_a$ | kg/m³ | ISO 5801 §12.9.2 | $\rho_a = P_a / (R_{\text{wet}}T_a)$, $\;R_{\text{wet}} = R_{\text{dry}}/(1 - 0.378\,p_v/P_a)$ (2) |
| Dynamic viscosity | $\mu$ | Pa·s | ISO 5801 Eq. (27) | $\mu = (17.1 + 0.048\,t_a)\times 10^{-6}$ (3) |
| **Volume flow rate** | $Q$ | m³/s | nozzle $\Delta p_{\text{noz}} = p_6 - p_8$, Annex A.4 | $Q = \dfrac{\varepsilon\sqrt{2\Delta p_{\text{noz}}\rho_{up}}}{\rho_a}\sum_i C_iA_i$, $\;\rho_{up} = \rho_a(1 + p_6/P_a)$ (4) |
| **Fan static pressure** | $p_{fs}$ | Pa | chamber ring $p_4$ | $p_{fs} = p_4$ (5) |
| Fan dynamic pressure | $p_{fd}$ | Pa | $Q$, $A_2$ | $p_{fd} = \tfrac{1}{2}\rho_a (Q/A_2)^2$ (6) |
| **Fan pressure** | $p_f$ | Pa | – | $p_f = p_{fs} + p_{fd}$ (7) |
| Angular velocity | $\omega$ | rad/s | measured $N$ | $\omega = 2\pi N/60$ (8) |
| Shaft power (only with a torque meter) | $P_m$ | W | not measured | $P_m = M\omega$ (9) |
| Specific energy | $Y$ | J/kg | – | $Y = p_f/\rho_a$ (10) |
| **Overall (wire-to-air) efficiency** | $\eta_e$ | – | ISO 5801 §3.53 | $\eta_e = Q\,p_f/P_e$ (11) |
| Static efficiency | $\eta_{es}$ | – | ISO 5801 §15.2.2 | $\eta_{es} = Q\,p_{fs}/P_e$ (12) |
| Flow coefficient | $\varphi$ | – | D1 definition ($0.129$ at design) | $\varphi = Q/(\omega D^3)$ (13) |
| Loading coefficient | $\psi$ | – | D1 definition ($0.0131$ at design) | $\psi = p_f/(\rho_a\omega^2D^2)$ (14) |

Standard air (ISO 5801 Table 10): $20^\circ\text{C}$, $101\,325\text{ Pa}$, $40\%\text{ RH}$, $\rho = 1.200\text{ kg/m}^3$, $\mu = 18.06\times 10^{-6}\text{ Pa·s}$. The Release 1 symbols $\Delta p_s$ and $\Delta p_0$ correspond to $p_{fs}$ and $p_f$ here (see 5.1.2).

---

## 5.3 Test bench design

```mermaid
flowchart LR
  A["Ambient air<br/>pa, Ta, h"] --> F["Fan under test<br/>D = 630 mm"]
  F --> C1["Chamber 1<br/>2.4 x 2.4 m<br/>ring p4 = p_fs"]
  C1 --> S["Two settling<br/>screens"]
  S --> N["Nozzle plate<br/>5 nozzles<br/>dp_noz = p6 - p8"]
  N --> C2["Chamber 2<br/>ring p8"]
  C2 --> B["Cell straightener,<br/>duct, auxiliary fan (VFD)"]
  B --> E["Exhaust"]
```

![Figure 2.E - Test_Layout](images/E05_3_Test_Bench_Layout.jpeg)

_Figure 2:_ Test bench layout.

### 5.3.1 Zones, dimensions and ISO 5801 basis

| Zone | Function | Adopted dimension | ISO 5801 basis and check |
| :--- | :--- | :--- | :--- |
| **Inlet** | free intake; fan flush on the front wall with gasket | no obstruction within $1.5\,D_1 = 0.95\text{ m}$ axially and $2.5\,D_1 = 1.58\text{ m}$ across; draught $< 1\text{ m/s}$ | Annex I (tube axial fan), §6.9 |
| **Chamber 1** | receives the swirling jet | $2.4 \times 2.4\text{ m}$, $A_4 = 5.76\text{ m}^2$, $A_4/A_2 = 18.5$; $J = 2.0\text{ m}$ | $A_4 \ge 16\,A_2 = 4.99\text{ m}^2$ (§9.5.2, Formula 16); $J \ge 2D_{h2} = 1.26\text{ m}$; $v_c = 0.82\text{ m/s}$ |
| **Ring p4 (plane ④)** | measures $p_{fs}$ | 4 wall taps at $0.5\,J = 1.0\text{ m}$, **upstream** of the screens | Fig. 10; keeps the screen loss (a few Pa) out of $p_f$ |
| **Settling screens** | homogenise the profile | 2 perforated screens $0.20\text{ m}$ apart, porosity $60\%$ and $50\%$ | §9.3.3 blow-through and §9.3.4 reverse-flow tests |
| **Nozzle plate** ($x = 3.4\text{ m}$) | flow metering | 5 long-radius nozzles, symmetric, total throat area $0.1733\text{ m}^2$ | A.4.1–A.4.2: centres $\ge 1.5\,d$ from the wall and $\ge 3\,d$ apart; throat $0.6\,d$ |
| **Chamber 2** | collects the jets; ring p8 | $L = 3.0\text{ m}$, $L/D_5 = 1.11 \ge 1.0$ | §9.5.3 |
| **Cell straightener, duct, auxiliary fan** | sets the operating point (VFD, no damper) | $w = 0.075D = 47.3\text{ mm}$, $L = 0.45D = 283.5\text{ mm}$, $e \le 0.005D$; duct $\ge 2D$ | §10.3.2, §10.2.3, Fig. 17 |

| Nozzle | Ø [mm] | Throat area [m²] | Centre $(y,z)$ [m] |
| :--- | ---: | ---: | :--- |
| **N1a / N1b** | 250 | 0.04909 | (0.40, 1.20) / (2.00, 1.20) |
| **N2a / N2b** | 200 | 0.03142 | (1.20, 0.50) / (1.20, 1.90) |
| **N3** | 125 | 0.01227 | (1.20, 1.20) |

![Nozzle plate](images/E5_nozzle_plate.jpeg)

_Figure 3:_ Nozzle plate sketch.

* **Nozzle use.** Sealing nozzles with airtight plugs keeps $100\text{ Pa} \le \Delta p_{\text{noz}} \le 650\text{ Pa}$ and $Re_d > 1.2\times 10^4$ (the lower limit reduces the uncertainty, the upper one is set by the auxiliary fan). At $Q_{\text{des}}$ all nozzles are open: throat velocity $27.3\text{ m/s}$, $\Delta p_{\text{noz}} = 456\text{ Pa}$. They may be used uncalibrated for $\Delta p < 10\text{ kPa}$ (A.4).
* **Auxiliary fan.** Near free delivery chamber 1 is at about ambient pressure, so chamber 2 sits at about $-510\text{ Pa}$; with about $100\text{ Pa}$ for straightener, duct and exhaust, the auxiliary fan must deliver $5.0\text{ m}^3/\text{s}$ at $650\text{ Pa}$ ($3.3\text{ kW}$ air power, $7.5\text{ kW}$ motor with VFD). Without it, free delivery is unreachable. It must not surge during the test.
* **Taps.** Four taps at the centres of the four sides of each rectangular section, bore $1.5-5\text{ mm}$, burr-free, equal tube lengths (§12.8.6–12.8.8).

---

## 5.4 Instrumentation and data acquisition

```mermaid
flowchart TB
  S1["PTB110<br/>pa"] --> D
  S2["HMP110<br/>Ta, h"] --> D
  S3["Setra 264 (DP1)<br/>p4 = p_fs"] --> D
  S4["Setra 264 (DP2)<br/>dp_noz"] --> D
  S5["Fluke 930<br/>N"] --> D
  S6["WT333E<br/>Pe"] --> D
  D["DAQ: 24-bit, simultaneous, fs >= 1 kHz,<br/>25 Hz low-pass on pressures, mean over >= 60 s"] --> R["Python reduction (notebook E04, reduce()):<br/>Eqs. 1-14, conversion to N0 and rho0 (Eqs. 15-18)"]
  R --> U["Results with U (k = 2), Eq. 19"]
```

### Table 2. Instrumentation (accuracies from the manufacturers' datasheets [13]–[17])

| Magnitude | Instrument | Range used | Accuracy (datasheet) | ISO 5801 requirement |
| :--- | :--- | :--- | :--- | :--- |
| **Barometric pressure** $p_a$ | Vaisala PTB110 | $900 - 1100\text{ hPa}$ (model range $500 - 1100\text{ hPa}$) | $\pm 0.3\text{ hPa}$ at $+15\dots+25^\circ\text{C}$ ($\pm 0.6\text{ hPa}$ at $0\dots40^\circ\text{C}$); stability $\pm 0.1\text{ hPa/yr}$ | §12.8.1: $\pm 200\text{ Pa}$ |
| **Air temperature** $T_a$ | Vaisala HMP110 (Pt1000, analog output) | $0 - 40^\circ\text{C}$ | $\pm 0.2^\circ\text{C}$ | §12.6.2: $\pm 1^\circ\text{C}$ |
| **Relative humidity** $h$ | Vaisala HMP110 | $0 - 90\%\text{ RH}$ | $\pm 1.5\%\text{ RH}$ at $0\dots40^\circ\text{C}$; stability $\pm 2\%\text{ RH}$ / 2 yr | – |
| **Chamber pressure** $p_4$ ($= p_{fs}$) | Setra 264, option F (DP1) | $0-100$, $250$ or $500\text{ Pa}$ (smallest range $\ge 1.05\times$ reading) | $\pm 0.25\%\text{ FS}$ (non-linearity $0.22\%$, hysteresis $0.10\%$); thermal $0.033\%\text{ FS}/100^\circ\text{F}$; stability $0.5\%\text{ FS/yr}$ | §12.8.2: $\pm 1\%$ or $1.5\text{ Pa}$ |
| **Nozzle pressure drop** $\Delta p_{\text{noz}}$ | Setra 264, option F (DP2) | $0-250$, $500$ or $1000\text{ Pa}$ (same rule) | same as DP1 | A.2: $\pm 1.4\%$ of reading |
| **Rotational speed** $N$ | Fluke 930 optical tachometer (or fixed laser sensor of the same class with TTL output) | $1 - 99\,999\text{ rpm}$, sensing distance $\le 500\text{ mm}$ | $\pm (0.02\%\text{ rdg} + 1\text{ digit})$ | §12.3: $\pm 0.5\%$ |
| **Electrical power** $P_e$ | Yokogawa WT333E, 3P3W, $600\text{ V} \times 5\text{ A}$ ($6\text{ kW}$ range) | measured at the VFD input (Annex F) | $\pm (0.1\%\text{ rdg} + 0.05\%\text{ range})$ at $45-66\text{ Hz}$ | §12.4: class 0.5, $\pm 2\%$ total |

Placement: barometer and temperature/humidity probe at the inlet plane, shielded from radiation and from the intake stream; the tachometer off-axis on a tripod, aimed at a reflective marker on the hub (the $500\text{ mm}$ sensing distance must be reconciled with the intake clearance of 5.3.1). All instruments carry traceable certificates, renewed every 12 months (§12.1). Datasheet notes: the Setra accuracy is the RSS of non-linearity, hysteresis and repeatability at constant temperature; the PTB110 components are $\pm 2\sigma$ limits, which agrees with the ISO 5801 §17.6 reading of accuracies as $95\%$ values.

---

## 5.5 Test procedure and data reduction

### 5.5.1 Example test matrix

The 12 points below are a starting set; points are added where the curve changes shape (ISO 5801 §7.7), in particular near the stall region and the BEP.

| # | Target Q [m³/h] | Open nozzles | Expected Δp_noz [Pa] | DP2 range [Pa] |
|---:|---:|---|---:|---|
| 1 | 17 000 | N1a + N1b + N2a + N2b + N3 | 456 | 0–500 |
| 2 | 15 300 | N1a + N1b + N2a + N2b + N3 | 370 | 0–500 |
| 3 | 13 600 | N1a + N1b + N2a + N2b | 338 | 0–500 |
| 4 | 11 900 | N1a + N1b + N2a + N3 | 334 | 0–500 |
| 5 | 10 200 | N1a + N2a + N2b + N3 | 320 | 0–500 |
| 6 | 8 500 | N1a + N1b | 355 | 0–500 |
| 7 | 6 800 | N1a + N2a | 338 | 0–500 |
| 8 | 5 100 | N1a + N3 | 328 | 0–500 |
| 9 | 3 400 | N2a + N3 | 288 | 0–500 |
| 10 | 2 040 | N2a | 201 | 0–250 |
| 11 | 1 020 | N3 | 330 | 0–500 |
| 12 | 0 (shut-off) | all plugged | – | – |

### 5.5.2 Data reduction

```mermaid
flowchart LR
  M["Raw means<br/>pa, Ta, h, dp_noz, p4, N, Pe"] --> A["rho_a, mu<br/>Eqs. 1-3"]
  A --> B["Q<br/>Eq. 4"]
  B --> C["p_fs, p_fd, p_f<br/>Eqs. 5-7"]
  C --> D["P_u, eta_e, eta_es, phi, psi<br/>Eqs. 10-14"]
  D --> E["Conversion to N0, rho0<br/>Eqs. 15-18"]
  E --> F["U (k = 2) of every result<br/>Eq. 19"]
```

The nozzle coefficient is $C_i = \alpha_i = 0.9986 - 7.006/\sqrt{Re_d} + 134.6/Re_d$ (Formula A.3, chamber case $\beta = 0$). Steps 1–5 are implemented in the function `reduce()` of `experimentation/E04_operating_point_estimation.ipynb` (a first-order expansibility factor is used there; the final data use Formula A.4).

### 5.5.3 Performance correction (similarity, with density)

The induction-motor speed changes slightly with load (slip) and the air density changes between days, so ISO 5801 (clauses 14 and 15.3) requires conversion to $N_0 = 1400\text{ rpm}$ **and** $\rho_0 = 1.2\text{ kg/m}^3$:

$$Q_C = Q\,\frac{N_0}{N} \;(15) \qquad p_{f,C} = p_f\,\frac{\rho_0}{\rho_a}\left(\frac{N_0}{N}\right)^2 \;(16) \qquad P_{e,C} = P_e\,\frac{\rho_0}{\rho_a}\left(\frac{N_0}{N}\right)^3 \;(17) \qquad \eta_C = \eta \;(18)$$

($p_{fs,C}$ scales like $p_{f,C}$; the specific energy $Y$ scales with $(N_0/N)^2$ only.) A $3\%$ density deviation changes $p_f$ at the design point by $4\text{ Pa}$, about twice its uncertainty, so the density ratio is not optional. The conversion is limited to $|N/N_0 - 1| \le 5\%$ and $|\rho_a/\rho_0 - 1| \le 10\%$ (§14.1, §15.3.1; otherwise ISO 13348 [4]); the power conversion is approximate for a motor-integrated unit. The converted points give the curves $p_{f,C}$, $p_{fs,C}$, $P_{e,C}$, $\eta_e$ and $\eta_{es}$ against $Q_C$.

---

## 5.6 Errors identification

Following the course exercise E2 (*Your project*), the error of every device is taken from its technical documentation and used directly as its uncertainty $w$. As in E2, and as ISO 5801 §17.6 allows, the tolerances are read as $95\,\%$ values, so the propagated result is also a $95\,\%$ uncertainty ($k = 2$ equivalent).

### Table 3. Errors of the measuring devices

| Magnitude | Device | Error $w$ (technical documentation) | Value used |
| :--- | :--- | :--- | ---: |
| Barometric pressure $p_a$ | Vaisala PTB110 [13] | $\pm 0.3\text{ hPa}$ (+15…+25 °C) | $\pm 30\text{ Pa}$ |
| Air temperature $T_a$ | Vaisala HMP110 [14] | $\pm 0.2\,^\circ\text{C}$ (0…40 °C) | $\pm 0.2\,^\circ\text{C}$ |
| Relative humidity $h$ | Vaisala HMP110 [14] | $\pm 1.5\,\%\text{ RH}$ (0…90 %) | $\pm 0.015$ |
| Chamber pressure $p_4 = p_{fs}$ | Setra 264, $0-100\text{ Pa}$ [15] | $\pm 0.25\,\%\text{ FS}$ (option F) | $\pm 0.25\text{ Pa}$ |
| Nozzle pressure drop $\Delta p$ | Setra 264, $0-500\text{ Pa}$ [15] | $\pm 0.25\,\%\text{ FS}$ | $\pm 1.25\text{ Pa}$ |
| Speed $N$ | Fluke 930 [16] | $\pm (0.02\,\%\text{ rdg} + 1\text{ digit})$ | $\pm 1.3\text{ rpm}$ |
| Electrical power $P_e$ | Yokogawa WT333E, 6 kW range [17] | $\pm (0.1\,\%\text{ rdg} + 0.05\,\%\text{ range})$ | $\pm 4.3\text{ W}$ |
| Nozzle coefficient $C$ | ISO 5801 A.4.5 [1] | $\pm 1.2\,\%$ | $\pm 1.2\,\%$ |
| Nozzle throat area | ISO 5801 Table 12 [1] | $\pm 0.2\,\%$ | $\pm 0.2\,\%$ |
| Fan outlet area $A_2$ | ISO 5801 Table 12 [1] | $\pm 0.5\,\%$ | $\pm 0.5\,\%$ |
| Impeller diameter $D$ | tape / caliper | $\pm 0.25\,\%$ | $\pm 0.25\,\%$ |

**Errors not included** (they can only be determined on a built bench; the bench of this project is a design). For each one, this is how it would be treated:

| Error | How it would be determined |
| :--- | :--- |
| Chamber leakage | leakage test of Annex C; ISO 5801 §6.10 requires it to be negligible and it is never used as a correction |
| Pressure-tap error | ring check, taps within $5\,\%$ of their mean (§9.3.2) |
| Zero drift | zero of the transducers before and after each series (§12.8.4) |
| Repeatability (Type A) | standard deviation of each averaging window ($\ge 60\text{ s}$) and of the three repeated points of 5.5.1 |
| Calibration age | calibration certificate of each transducer, dated before the campaign |

The impeller efficiency, also limited by ISO 5801 Table 13, requires the shaft torque, which is not measured; $\eta_e$ therefore has no ISO limit.

---

## 5.7 Propagation of uncertainties

### 5.7.1 Method and operating point

The first-order propagation of the GUM (JCGM 100 [6]) is applied to the data-reduction chain of Eqs. (1)–(14),

$$u^2(y) = \sum_i \left( \frac{\partial y}{\partial x_i} \right)^2 w_i^2 \quad \mathbf{(19)}$$

In the Python package `uncertainties` (as in E2) this is automatic: every measured magnitude is a `ufloat(value, w)` with $w$ from Table 3, and the result of the chain carries its uncertainty. Quantities used in several equations ($\rho_a$, $N$, $A_2$, $D$) are a single variable, so their correlations are included. Notebook: `experimentation/E04_operating_point_estimation.ipynb`.

**Operating point close to the BEP (OP-A).** The ErP optimum of the SODECA HC-71-6T/H IE3 catalogue ($15\,863\text{ m}^3/\text{h}$, $100\text{ Pa}$ total, $704\text{ W}$, $\eta = 62.8\,\%$; reference fan $D = 710\text{ mm}$, $940\text{ rpm}$) is scaled to the project fan with the fan laws ($k_Q = 1.0405$, $k_p = 1.7465$, $k_P = 1.8172$) at the nominal laboratory air ($101\,000\text{ Pa}$, $20\,^\circ\text{C}$, $50\,\%\text{ RH}$, $\rho_a = 1.195\text{ kg/m}^3$). The catalogue curve is digitised from the manufacturer's figure (about $\pm 2\text{ Pa}$), so the operating point is a reference value, not a measurement.

| Quantity | Value at OP-A |
| :--- | ---: |
| Flow rate $Q$ | $16\,506\text{ m}^3/\text{h}$ ($4.585\text{ m}^3/\text{s}$) |
| Static pressure $p_{fs} = p_4$ | $44.3\text{ Pa}$ |
| Electrical power $P_e$ | $1274\text{ W}$ |
| Nozzles open / $\Delta p$ | all five, $430\text{ Pa}$ (range $0-500\text{ Pa}$); $p_4$ on the $0-100\text{ Pa}$ range |

### 5.7.2 Results

| Result | Value $\pm\,w$ | Relative [%] | ISO 5801 Table 13 limit [%] | |
| :--- | ---: | ---: | ---: | :---: |
| Air density $\rho_a$ [kg/m³] | $1.1950 \pm 0.0010$ | 0.08 | 0.4 | ✓ |
| **Flow rate $Q$** [m³/h] | $16\,506 \pm 203$ | **1.23** | 2.0 | ✓ |
| **Static pressure $p_{fs}$** [Pa] | $44.3 \pm 0.25$ | **0.56** | — | |
| Dynamic pressure $p_{fd}$ [Pa] | $129.3 \pm 3.4$ | 2.65 | 4.0 | ✓ |
| **Fan pressure $p_f$** [Pa] | $173.6 \pm 3.4$ | **1.98** | 1.4 | ✗ |
| Electrical power $P_e$ [W] | $1274 \pm 4.3$ | 0.34 | — | |
| Air power $P_u = Q\,p_f$ [W] | $796 \pm 25$ | 3.14 | 2.5 | ✗ |
| **Efficiency $\eta_e = P_u/P_e$** [–] | $0.625 \pm 0.020$ | **3.16** | — | |
| Static efficiency $\eta_{es}$ [–] | $0.160 \pm 0.002$ | 1.4 | — | |
| Flow coefficient $\varphi$ [–] | $0.1251 \pm 0.0018$ | 1.4 | — | |
| Pressure coefficient $\psi$ [–] | $0.0170 \pm 0.0003$ | 1.8 | — | |

**Which device dominates** (`error_components`, share of the variance): the nozzle coefficient $C$ gives $96\,\%$ of the error of $Q$, $82\,\%$ of $p_f$ and $89\,\%$ of $\eta_e$; the outlet area $A_2$ gives a further $14\,\%$ of $p_f$. The instruments (Setra, Fluke, Yokogawa, Vaisala) together contribute less than $3\,\%$ of the error of $p_f$ and about $3\,\%$ of that of $\eta_e$.

![Expected fan curve with uncertainty](images/E5_uncertainty_curve.png)

_Figure 4:_ The same estimate repeated along the scaled catalogue curve (26 flow rates). Left: $p_f$ with its uncertainty band and $p_{fs}$ with error bars. Right: relative uncertainty against the ISO 5801 Table 13 limits (dashed). The $1.4\,\%$ limit on $p_f$ holds up to about $14\,600\text{ m}^3/\text{h}$ and the $2.5\,\%$ limit on $P_u$ up to about $14\,300\text{ m}^3/\text{h}$; $U(Q)$ stays at $1.2\,\%$ along the whole curve.

### 5.7.3 The same estimate at the operating points of the 3D CFD

The estimate of 5.7.2 is repeated at three points of the CFD curve of the project fan (Section 4.2): its best-efficiency point, free delivery and $p_2 = 100\text{ Pa}$. $Q$ and $p_{fs} = p_2$ are those of the CFD table; $p_f = p_{fs} + p_{fd}$ is recomputed with the bench definition (5.1.2), and the CFD mechanical power is used only as an illustrative value of $P_e$ (the motor efficiency is not known).

| CFD point | Nozzles open ($\Delta p_{\text{noz}}$) | $Q$ [m³/h] | $p_{fs}$ [Pa] | $p_f$ [Pa] | $U(Q)$ [%] | $U(p_f)$ [%] | $U(P_u)$ [%] | $U(\eta_e)$ [%] |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| BEP ($p_2 = 50\text{ Pa}$) | N1a + N2a ($394\text{ Pa}$) | $7\,340$ | $50$ | $75.6$ | $1.23$ | $0.96$ ✓ | $2.11$ ✓ | $2.16$ |
| Free delivery ($p_2 = 0$) | N1a + N2a + N2b ($381\text{ Pa}$) | $10\,030$ | $0$ | $47.7$ | $1.23$ | $2.70$ ✗ | $3.85$ ✗ | $3.88$ |
| $p_2 = 100\text{ Pa}$ | N1a ($326\text{ Pa}$) | $4\,072$ | $100$ | $107.9$ | $1.23$ | $0.61$ ✓ | $1.53$ ✓ | $1.59$ |
| *ISO 5801 Table 13 limit* | | | | | *2.0* | *1.4* | *2.5* | *—* |

At the CFD best-efficiency point the bench meets every limit of Table 13, because only $34\,\%$ of $p_f$ is dynamic pressure (against $74\,\%$ at OP-A). At free delivery $p_{fs} = 0$ and all of $p_f$ is dynamic pressure, so the limits on $p_f$ and $P_u$ are not met, as at OP-A. The relative uncertainty of $Q$ is the same at the three points ($1.23\,\%$, dominated by the nozzle coefficient). The result confirms that the bench is adequate for the project fan around its best-efficiency point.

### 5.7.4 Conclusions

1. **Flow, static pressure and power** are measured within the ISO 5801 limits: $Q \pm 1.2\,\%$ (limit $2.0\,\%$), $p_{fs} \pm 0.25\text{ Pa}$, $P_e \pm 0.3\,\%$.
2. **Fan pressure and air power near the BEP do not meet Table 13** ($1.98\,\%$ against $1.4\,\%$; $3.14\,\%$ against $2.5\,\%$). The cause is structural: $74\,\%$ of $p_f$ is dynamic pressure $p_{fd} \propto Q^2/A_2^2$, so the relative error of $Q$ and $A_2$ is doubled. At part load, below about $14\,000\text{ m}^3/\text{h}$, the limits are met, and so they are at the best-efficiency point of the CFD curve (5.7.3).
3. **Efficiency:** $\eta_e = 0.625 \pm 0.020$ ($\pm 3.2\,\%$), dominated by $P_u = Q\,p_f$. The electrical power contributes less than $0.5\,\%$.
4. **What would improve it:** the instruments are not the limit; the nozzle coefficient and the outlet area are. With a calibrated nozzle plate ($C \pm 0.3\,\%$) and $A_2$ measured to $\pm 0.2\,\%$, the notebook gives $Q \pm 0.39\,\%$, $p_f \pm 0.67\,\%$, $P_u \pm 1.0\,\%$ and $\eta_e \pm 1.1\,\%$, inside every limit.
5. **Scope:** this is a pre-test estimate with datasheet and standard values only (ISO 5801 §17 recommends it before testing; the post-test analysis, with the measured repeatability and the calibration certificates, requires the built bench). The errors of the second table of 5.6 would be added then.

---

## 5.8 User's Guide

```mermaid
flowchart LR
  P["1 Safety and<br/>commissioning"] --> Q["2 Preparation<br/>and zeroing"] --> R["3 Warm-up"] --> S["4 12 points,<br/>free delivery to shut-off"] --> T["5 Checks and<br/>repeat 3 points"] --> U["6 Zero check,<br/>data reduction"] --> V["7 Shutdown"]
```

### 5.8.1 Safety

* Two people present; nobody enters a chamber while any fan is energised (doors locked, lock-out/tag-out); emergency stop of both fans within reach.
* Guards installed, inlet clear, hearing protection when a fan runs; specimen ($\le 40\text{ kg}$) lifted with a hoist.
* Chamber designed for $\pm 1000\text{ Pa}$ (about $500\text{ Pa}$ expected at shut-off); stop if the walls vibrate or joints open; keep stall and shut-off points as short as the averaging window allows and watch motor current and winding temperature.

### 5.8.2 Commissioning (once, and after any modification)

| Check | Procedure | Acceptance |
| :--- | :--- | :--- |
| **Leakage** | ISO 5801 Annex C (chambers and nozzle plate) | $\le 0.5\%$ of maximum flow; never corrected for |
| **Ring check** | each tap of p4 and p6 separately at near-maximum flow (§9.3.2, §12.8.10) | each within $5\%$ of the mean; otherwise 8 taps |
| **Screens, blow-through** | velocity traverse, all nozzles open (§9.3.3) | $< 2\text{ m/s}$ or $\le 125\%$ of the mean |
| **Reverse flow** | varying openings at the chamber entrance (§9.3.4) | pressure downstream of the screens lower than at plane ④ |
| **Nozzles** | four diameters at $45^\circ$ (A.4.2) | within $\pm 0.002\,d$ of the mean; throat $0.6\,d$; burr-free |
| **Calibration** | certificates of all instruments (Table 2) | issued less than 12 months ago |

### 5.8.3 Test procedure

1. **Prepare:** record date, operator, specimen, configuration A-01; mount the specimen flush with its gasket; check free rotation and direction; fix the reflective marker and align the tachometer.
2. **Connect:** motor through the power analyzer; DP1 between ring p4 and ambient, DP2 between p6 and p8, equal tube lengths; barometer and T/RH probe at the inlet plane; choose each transducer range as the smallest with full scale $\ge 1.05\times$ the reading.
3. **Zero** all transducers with the fans stopped and record the zeros; start the DAQ and check the channels.
4. **Warm up** at the highest flow until the input power changes by less than $1\%$ in $10\text{ min}$.
5. **For each point (1 to 12):** open the listed nozzles and plug the others; set the VFD until $\Delta p_{\text{noz}}$ is within $\pm 5\%$ of the target (shut-off: all plugged, auxiliary fan off); wait for steady state (drift of $\Delta p_{\text{noz}}$ and $p_4$ below $0.5\%$ in $30\text{ s}$); acquire $\ge 60\text{ s}$ ($120\text{ s}$ near stall); save raw signals, means, standard deviations and $p_a$, $T_a$, $h$.
6. **Return** from point 12 to 1 repeating at least three points to check repeatability and hysteresis.
7. **Check the zeros** without disturbing the transducers (§12.8.4); if a zero moved by more than $0.3\text{ Pa}$, correct it and repeat the last three points.

### 5.8.4 Validity checks for each point

| Check | Criterion |
| :--- | :--- |
| **Nozzle $\Delta p$** | $100 \le \Delta p_{\text{noz}} \le 650\text{ Pa}$; $Re_d > 1.2\times 10^4$ |
| **Speed and density** | $\lvert N/N_0 - 1\rvert \le 5\%$; $\lvert \rho_a/\rho_0 - 1\rvert \le 10\%$ |
| **Ambient stability** | $p_a$, $T_a$, $h$ within $\pm 0.2\%$, $\pm 0.3\text{ K}$, $\pm 2\%\text{ RH}$ during the series |
| **Repeatability, continuity** | repeated points agree within the uncertainty of 5.7; $Q$ versus $p_f$ continuous across nozzle changes |
| **Screen loss** | $p_4 - p_6$ only a few Pa |

### 5.8.5 Data processing, shutdown and troubleshooting

* **Record sheet** (one row per point): # | nozzles | $p_a$ [Pa] | $T_a$ [°C] | $h$ [%] | $\Delta p_{\text{noz}}$ [Pa] | $p_4$ [Pa] | $N$ [rpm] | $P_e$ [W] | time [s] | remarks.
* **Reduction:** Eqs. (1)–(18) with `reduce()` of the notebook; convert to $N_0$, $\rho_0$; $U$ ($k = 2$) with the measured Type A values; plot $p_{f,C}$ and $p_{fs,C}$ against $Q_C$ with $\pm U$ bars together with the D1 point and the CFD values, and $P_{e,C}$, $\eta_e$, $\eta_{es}$. The report states category and configuration (A-01), specimen, ancillaries, ambient and reference conditions and uncertainties (§6.11).
* **Shutdown:** stop the auxiliary fan first, then the specimen; wait for rotation to stop; store the plugs; commit the data and raw signals to the repository; recalibrate annually.

| Symptom | Probable cause | Action |
| :--- | :--- | :--- |
| Ring p4 taps differ by more than $5\%$ | blocked or leaking tube, burr | clean or replace the tube, redo the ring check |
| $\Delta p_{\text{noz}}$ does not follow the VFD | leaking plug, wrong nozzles open | check plugs and combination |
| Oscillating pressures | auxiliary fan surge or specimen stall | change the VFD frequency, extend the averaging |
| Power drifts upwards | motor not warmed up | extend the warm-up |
| Points do not repeat, curve jumps at a nozzle change | ambient changes, zero drift, leaking plug | zero check, ambient log, repeat the leakage test |

---

## 5.9 Limitations and open items

1. The uncertainty is an *a priori* (pre-test) estimate with datasheet and ISO 5801 values; the bench is a design and has not been built. Leakage, tap error, zero drift, repeatability and calibration age are not included; 5.6 states how each would be determined. The post-test analysis required by ISO 5801 §17 is outside the scope of this project.
2. The operating points come from the digitised catalogue curve scaled with the fan laws; power away from the BEP is illustrative.
3. Shaft torque is not measured, so the impeller-efficiency limit of Table 13 cannot be checked; $\eta_e$ is wire-to-air and includes the drive (power at the VFD input, Annex F).
4. To be confirmed: the outlet-area definition for an axial fan (ISO 13349; with the hub deducted, $p_{fd}$ at the design flow would be $195\text{ Pa}$ instead of $138\text{ Pa}$), the exact expansibility factor (A.4), the leakage acceptance level (§6.10) and conversions outside $\pm 5\%$ speed and $\pm 10\%$ density (ISO 13348).
5. ISO 5801 §9.5.1 note 2 allows the chamber pressure tap "for fans with uniform flow without swirl". The project fan has small swirl (swirl dynamic pressure $6\text{ Pa}$ in D1, not credited to the fan, Annex G): the supervisor should confirm it, otherwise a category B test with an outlet duct simulation of $2-4\,D_{h2}$ (Annex G) is the alternative.
6. The bench is for stationary points; unsteady behaviour (stall, $BPF = 233\text{ Hz}$) is out of scope. The pressure definitions and the free-delivery design point must be agreed with the Design module (5.1.2).

---

## Bibliography

1. UNE-EN ISO 5801:2019, *Ventiladores. Ensayos aerodinámicos con circuitos normalizados* (Spanish adoption of ISO 5801:2017, *Fans — Performance testing using standardized airways*, 3rd ed., Geneva, 2017; Amendment 1:2025 also exists).
2. ISO 13349, *Fans — Vocabulary and definitions of categories*.
3. ISO 5168, *Measurement of fluid flow — Procedures for the evaluation of uncertainties*.
4. ISO 13348, *Industrial fans — Tolerances, methods of conversion and technical data presentation*.
5. ANSI/AMCA 210-16 (ANSI/ASHRAE 51-16), *Laboratory Methods of Testing Fans for Aerodynamic Performance Rating*.
6. JCGM 100:2008, *Evaluation of measurement data — Guide to the expression of uncertainty in measurement (GUM)*.
7. JCGM 101:2008, *Evaluation of measurement data — Supplement 1 to the GUM — Propagation of distributions using a Monte Carlo method*.
8. IEC 60751, *Industrial platinum resistance thermometers and platinum temperature sensors*.
9. Buck, A. L., "New equations for computing vapor pressure and enhancement factor", *Journal of Applied Meteorology*, 20(12), 1527–1532, 1981.
10. "Effect of Two- and Three-Dimensionally Designed Guide Vanes with Different Camber Length on Static Pressure Recovery of a Wall-Mounted Axial Fan", *Processes*, 9(9), 1595, 2021. https://www.mdpi.com/2227-9717/9/9/1595
11. "Diseño y construcción de un banco de pruebas de ventilador axial para los laboratorios de la Universidad Santo Tomás Seccional Tunja", Dialnet. https://dialnet.unirioja.es/descarga/articulo/10104442.pdf
12. Manufacturer data sheets: Soler & Palau HCFB/4-630/H; Sodeca HC-71-6T/H IE3 (https://d7rh5s3nxmpy4.cloudfront.net/CMP2671/files/1/SE07_HC_2019ES.pdf); Systemair AW 630D4-2.
13. Vaisala, *BAROCAP Barometer PTB110 — Datasheet B210681EN-E*, 2018.
14. Vaisala, *HMP110 Humidity and Temperature Probe — Datasheet B210852EN-R*, 2024.
15. Setra Systems, *Model 264 Low Differential Pressure Transducer — Datasheet SSP 264 Rev. M*.
16. Fluke, *930 Non-Contact Tachometer — Technical data*.
17. Yokogawa, *WT300E Series Digital Power Meters (WT310E/WT332E/WT333E) — Datasheet* (accuracy $\pm (0.1\%$ rdg $+ 0.05\%$ range), $45-66$ Hz). The file supplied with the project is the CT series current-sensor bulletin, which does not contain this specification.
18. Lebigot, E. O., *uncertainties: a Python package for calculations with uncertainties*, v3.x. https://pythonhosted.org/uncertainties/
19. Course notebooks E1 *Measurement of magnitudes*, E2 *Uncertainty management* and E3 *ISO 5801:2019*, Advanced Fluid Dynamics Design.
20. `experimentation/E04_operating_point_estimation.ipynb` (this project): data-reduction chain, error list and uncertainty at OP-A and along the curve for sections 5.6–5.7.
21. `experimentation/E04_errors_identification_and_propagation.ipynb` (this project, optional extended analysis): full budget with Type A/B sources, sensitivity cases and Monte Carlo check.
