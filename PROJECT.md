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

The discretization is 79 × 27 × 1, giving a base cell of approximately 5.6 mm in every direction. The thickness in the $z$ direction, $b = 5.6$ mm, is one base cell, and it is the same value used to compute the volumetric flow rate $Q = c_x\, b\, s$ in the post-processing. The material point is placed in the fluid region, upstream of the airfoil and inside the background box.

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

The turbulence model is [$k$-$\omega$ SST]. Its inlet values are defined by the turbulence intensity and the viscosity ratio:

| Quantity | Value |
| :--- | :--- |
| Turbulence intensity $Tu$ | [2] % |
| Turbulent kinetic energy $k = \tfrac32 (Tu\,\|\mathbf{W}_1\|)^2$ | ≈ 0.94 m²/s² |
| Viscosity ratio $\nu_t/\nu$ | [10] |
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

The simulation was run at the design point of the mean line analysis ($\mathbf{W}_1=(18.03,\,35.17,\,0)$ m/s, $p_{out}=0$ Pa) with the mesh of Section 2 and the boundary conditions of Section 3. The airfoil used is the NACA 56-410, with chord $c = 28.3$ mm and stagger angle $\xi=57.5^\circ$. The depth of the domain is $b = 28.3$ mm, so the volumetric flow rate through one blade passage is $Q = c_x\,b\,s = 0.0768$ m³/s.

![Simultaion results](cfd_data/2D_cascade_sim_results.png)

### 4.2 Outlet flow angle

The outlet relative flow angle $\beta_2$ was obtained from the velocity profiles along a line located at [$0.3c\approx 8.5$ mm] downstream of the trailing edge, covering the whole pitch. The mass-weighted averages are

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

(Under construction)

# 5. Experimentation
The objective of this secction is to design, size, and validate a standardized aerodynamic test bench for the experimental characterization of a commercial wall-mounted axial fan, in full compliance with **UNE-EN ISO 5801:2019** [1].

In turbomachinery testing, the measured performance curve of an axial fan depends heavily on the upstream and downstream flow boundary conditions (inlet swirl, velocity profile distortion, and back-pressure recovery). Consequently, **ISO 5801:2019** defines four standardized installation categories (Categories A, B, C, and D) to guarantee reproducible laboratory measurements [1]. Because our selected fan is an un-ducted plate-mounted axial fan designed to draw air from an open space and discharge directly into the atmosphere, it corresponds to **Installation Category A (Free Inlet, Free Outlet)** [1, 2].

![SO 5801 Fan Category](<images/Figure 1 - Fan Installation Categories.png>)

### Experimental Overview

| Test Specimen & Operating Point | Test Bench & Metrology Setup |
| :--- | :--- |
| **Fan Model:** Soler & Palau HCFB/4-630/H | **Standard:** UNE-EN ISO 5801:2019 (Category A, Clause 9.4) |
| **Impeller Diameter ($D_1$):** $0.630\ \mathrm{m}$ | **Flowmeter:** Multi-nozzle bulkhead ($2\times\varnothing 315$, $\varnothing 224$, $\varnothing 160\ \mathrm{mm}$) |
| **Nominal Speed ($N_0$):** $1380\ \mathrm{rpm}$ | **Shaft Power:** Inline rotary torque sensor ($0\text{–}20\ \mathrm{N\cdot m}$) |
| **Max Flow Rate ($q_{V,\max}$):** $4.79\ \mathrm{m^3/s}$ | **ISO Table 13 Limits ($k=2$):** $q_V \le 2.0\%$ \| $p_f \le 1.4\%$ \| $P_a \le 2.0\%$ \| $\eta_t \le 2.8\%$ |

---

## 5.1 Governing Variables and Mathematical Formulation

Characterizing the steady-state aerodynamic and mechanical performance of the axial fan requires coupling ambient thermodynamic state measurements with pneumatic pressure differentials and direct impeller shaft mechanics.

### A. Master Variable Matrix

| Domain | Quantity | Symbol | Unit | Acquisition Method / Governing Relation |
| :--- | :--- | :---: | :---: | :--- |
| **Ambient State** | Barometric pressure | $p_a$ | $\mathrm{Pa}$ | Direct absolute pressure measurement in laboratory |
| **Ambient State** | Dry-bulb temperature | $T_a$ | $\mathrm{^\circ C}$ | Direct RTD measurement upstream of intake ($\Theta_a = T_a + 273.15\ \mathrm{K}$) |
| **Ambient State** | Relative humidity | $h_{\mathrm{rel}}$ | $-$ | Direct capacitive hygrometer reading ($p_v = h_{\mathrm{rel}}\,p_{\mathrm{sat}}(T_a)$) |
| **Fluid Properties** | Humid air density | $\rho$ | $\mathrm{kg/m^3}$ | Derived from $(p_a, T_a, h_{\mathrm{rel}})$ via ISO 5801 Eqs. (25)–(26) |
| **Fluid Properties** | Dynamic viscosity | $\mu$ | $\mathrm{Pa\cdot s}$ | Linear ISO 5801 correlation: $\mu(T_a) = (17.1 + 0.048\,T_a)\times 10^{-6}$ |
| **Aerodynamics** | Mass & volumetric flow | $q_m,\ q_V$ | $\mathrm{kg/s},\ \mathrm{m^3/s}$ | Multi-nozzle differential pressure $\Delta p$; $q_V = q_m / \rho_1$ |
| **Aerodynamics** | Chamber gauge static pressure | $p_{e3}$ | $\mathrm{Pa}$ | 4-tap piezometric ring depression at $0.5\,D_1$ upstream ($p_{e3} = p_{s3} - p_a < 0$) |
| **Aerodynamics** | Fan static & total pressure | $p_{fs},\ p_f$ | $\mathrm{Pa}$ | $p_{fs} \approx -p_{e3}$; $\quad p_f = p_{fs} + p_{d1}$ where $p_{d1} = \frac{1}{2}\rho_1 (q_V/A_1)^2$ |
| **Shaft Mechanics** | Rotational speed & torque | $N,\ M$ | $\mathrm{rpm},\ \mathrm{N\cdot m}$ | Optical encoder ($n = N/60$, $\omega = 2\pi n$) and inline rotary strain-gauge transducer |
| **Shaft Mechanics** | Impeller shaft power | $P_a$ | $\mathrm{W}$ | Direct mechanical input: $P_a = M \cdot \omega = \frac{2\pi N M}{60}$ |
| **Performance** | Total & static efficiency | $\eta_t,\ \eta_s$ | $-$ | $\eta_t = \dfrac{q_V \, p_f}{P_a}$, $\qquad \eta_s = \dfrac{q_V \, p_{fs}}{P_a}$ |

### B. Thermodynamic Air Density & Dimensionless Similarity Laws

1. **Humid Air State Reduction (ISO 5801 Clause 12.2):**  
   Because air density shifts with laboratory weather conditions, local density $\rho$ is computed continuously from the humid-air gas constant $R_w$ ($R_d = 287.05\ \mathrm{J/(kg\cdot K)}$, $R_v = 461.50\ \mathrm{J/(kg\cdot K)}$):
   $$R_w = \frac{R_d}{1 - \dfrac{p_v}{p_a}\left(1 - \dfrac{R_d}{R_v}\right)}, \qquad \rho = \frac{p_a}{R_w \, \Theta_a}$$

2. **Buckingham $\Pi$ Dimensionless Coefficients (ISO 5801 Clause 15):**  
   Normalizing volumetric flow, pressure rise, and shaft power by the rotor reference area ($A_1 = \frac{\pi}{4}D_1^2 = 0.3117\ \mathrm{m^2}$) and blade tip speed ($u_{\mathrm{tip}} = \pi n D_1$) yields the invariant machine characteristics:
   $$\varphi = \frac{q_V}{A_1 \, u_{\mathrm{tip}}}, \qquad \psi_t = \frac{p_f}{\frac{1}{2}\rho_1 u_{\mathrm{tip}}^2}, \qquad \psi_s = \frac{p_{fs}}{\frac{1}{2}\rho_1 u_{\mathrm{tip}}^2}, \qquad \lambda = \frac{P_a}{\frac{1}{2}\rho_1 A_1 u_{\mathrm{tip}}^3}$$
   At nominal speed ($N_0 = 1380\ \mathrm{rpm}$), the machine Reynolds number is $\mathrm{Re}_D = \frac{\rho u_{\mathrm{tip}} D_1}{\mu} \approx 1.88 \times 10^6 \gg 10^5$, confirming self-similar turbulent operation.

## 5.2 Proposed Instrumentation for Measurement and Data Acquisition

The measurement chain follows the standard metrological sequence: physical sensor $\rightarrow$ analogue signal conditioning $\rightarrow$ simultaneous-sampling data acquisition (DAQ) chassis $\rightarrow$ numerical post-processing and GUM uncertainty propagation (Figure 1).

```text
Physical sensor  →  Analogue / TTL transducer  →  DAQ chassis (NI cDAQ-9174)       →  Post-processing
                    (0–10 V / RTD / TTL)          (NI-9205, NI-9217, NI-9401)         (Python / GUM)