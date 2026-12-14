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

# 5. Experimentation - Aerodynamic Characterization Test Bench for Wall-Mounted Axial Fans (ISO 5801 / ANSI/AMCA 210)

## 5.1. Theoretical Framework & Regulatory Scope

To experimentally characterize the aerodynamic and energetic performance of wall-mounted helicoidal (axial-flow) fans—such as the **Soler & Palau (S&P) COMPACT HCFB/HCFT Series**—testing must be conducted under standardized installation conditions. According to **ISO 5801** (*Fans — Performance testing using standardized airways*) and its technically harmonized counterpart **ANSI/AMCA Standard 210** (*Laboratory Methods of Testing Fans for Aerodynamic Performance Rating*), wall-mounted axial fans are evaluated under **Installation Category A**: **Free Inlet, Free Outlet** (no ducting attached to either the suction or discharge side).

![SO 5801 Fan Category](<images/Figure 1 - Fan Installation Categories.png>)

Because attaching ducts directly to the fan casing alters the inflow velocity profile and suppresses radial tip-vortex development, a **multi-nozzle chamber test bench** is required. This facility decouples the fan's aerodynamic boundary conditions from the flow-metering instrumentation while allowing precise control over the system's hydraulic resistance.

---

## 5.2 Relevant Variables of the Axial Fan

### Table 1a. Ambient conditions and fluid properties

| Quantity | Symbol | Unit | How obtained / Notes |
| :--- | :---: | :---: | :--- |
| **Barometric pressure** | $P_a$ | $\text{Pa}$ | Measured in the test environment with an absolute barometer. |
| **Air temperature** | $T_a$ | $\text{K}$ | Measured at the fan inlet ($t_a$ in $^\circ\text{C}$). |
| **Air density** | $\rho$ | $\text{kg/m}^3$ | Computed from the ideal-gas equation of state: $\rho = \dfrac{P_a}{R \cdot T_a}$ **(1)**, where $R = 287.05\text{ J/(kg}\cdot\text{K)}$ is the specific gas constant of dry air. |
| **Dynamic viscosity** | $\mu$ | $\text{Pa}\cdot\text{s}$ | Computed with the linear correlation recommended by ISO 5801 for temperatures between $-20^\circ\text{C}$ and $100^\circ\text{C}$: $\mu(t_a) = (17.1 + 0.048 \cdot t_a) \times 10^{-6}$ **(2)**, with $t_a$ in $^\circ\text{C}$. |

---

### Table 1b. Machine operating quantities

| Quantity | Symbol | Unit | How obtained / Notes |
| :--- | :---: | :---: | :--- |
| **Volumetric flow rate** | $Q$ | $\text{m}^3/\text{s}$ | Air flow processed by the machine (determined via multi-nozzle differential pressure). |
| **Mass flow rate** | $\dot{m}$ | $\text{kg/s}$ | Air mass flow processed by the machine: $\dot{m} = \rho \cdot Q$. |
| **Static pressure rise** | $\Delta p_s$ | $\text{Pa}$ | Static pressure increase imparted by the fan to the fluid stream. |
| **Total pressure rise** | $\Delta p_0$ | $\text{Pa}$ | Total pressure increase imparted by the fan to the fluid stream: $\Delta p_0 = \Delta p_s + \frac{1}{2}\rho c_2^2$ **(3)**, where $c_2$ is the mean discharge velocity. |
| **Rotational speed** | $N$ | $\text{rpm}$ | Measured directly on the rotor shaft in the test bench. |
| **Angular velocity** | $\omega$ | $\text{rad/s}$ | $\omega = \dfrac{2\pi N}{60}$ **(4)** |
| **Shaft torque** | $M$ | $\text{N}\cdot\text{m}$ | Resisting mechanical torque opposed by the fan rotor. |
| **Absorbed mechanical power** | $P_m$ | $\text{W}$ | $P_m = M \cdot \omega$ **(5)** *(Note: for motor-integrated units without a torque meter, electrical input power $P_e$ is measured instead).* |

---

### Table 1c. Synthetic indicators and dimensionless parameters

| Quantity | Symbol | Unit | Formula | Notes |
| :--- | :---: | :---: | :---: | :--- |
| **Specific mechanical energy** | $Y$ | $\text{J/kg}$ | $Y = \dfrac{\Delta p_0}{\rho}$ **(6)** | Total energy imparted per unit mass of fluid. |
| **Mechanical (overall) efficiency** | $\eta$ | $-$ | $\eta = \dfrac{\Delta p_0 \cdot Q}{P_m} = \dfrac{\Delta p_0 \cdot Q}{M \cdot \omega}$ **(7)** | Static efficiency $\eta_s$ uses $\Delta p_s$ in the numerator. |
| **Flow coefficient** | $\varphi$ | $-$ | $\varphi = \dfrac{c_x}{U}$ **(8)** | $c_x$ = axial velocity; $U$ = blade peripheral tip speed ($U = \omega \cdot D/2$). |
| **Loading (pressure) coefficient** | $\psi$ | $-$ | $\psi = \dfrac{\Delta p_0}{\rho U^2}$ **(9)** | $U$ = blade peripheral tip speed (alternatively defined with $\frac{1}{2}\rho U^2$ in the denominator depending on convention). |

---

## 5.3. Test Bench Architecture & Functional Zones

The test facility consists of an airtight, rigid rectangular or cylindrical plenum divided into two primary chambers separated by a calibrated metering partition.

[Ambient Air] ──► (1) Test Fan ──► [Chamber 1: Receiving] ──► (2) Settling Screens ──► (3) Multi-Nozzle Wall ──► [Chamber 2: Discharge] ──► (4) Booster Fan & Throttling Valve ──► [Exhaust]

![Test_Layout](images/E05_3_Test_Bench_Layout.jpeg)


---

## 5.4 Proposed Instrumentation for Measurement and Data Acquisition

To determine the characteristic curve and efficiency of the wall-mounted axial fan in compliance with **ISO 5801 / ANSI/AMCA 210**, the test bench requires synchronous acquisition of thermodynamic, fluid-dynamic, and electro-mechanical parameters. Once steady-state operating conditions are reached for each throttling setting, analog and digital signals from the field sensors are routed through a centralized Data Acquisition (DAQ) system for real-time filtering, psychrometric compensation, and similarity normalization.

### Measurement & DAQ Architecture

```text
+---------------------------------------------------------------------------------------------------+
|                                   PHYSICAL TEST BENCH SENSORS                                     |
+-------------------------+-------------------------+-----------------------+-----------------------+
|  Ambient Conditions     |  Aerodynamic Pressures  |  Rotational Speed     |  Electrical Input     |
|  (External Lab Space)   |  (Chamber 1 & Nozzle)   |  (Inlet Plane)        |  (Motor Supply)       |
|  - Barometer (Pa)       |  - Piezometric Ring 1   |  - Optical Laser      |  - True-RMS Wattmeter |
|  - Pt100 RTD (Ta)       |    (Static Rise Δps)    |    Tachometer (N)     |    / Power Analyzer   |
|  - Hygrometer (φ)       |  - Nozzle Diff. Transd. |                       |    (Active Power Pe)  |
|                         |    (Flow Rate Q, Δpnoz) |                       |                       |
+------------+------------+------------+------------+-----------+-----------+-----------+-----------+
             |                         |                        |                       |
             | [RS-485 / 4-20 mA]      | [0-10 V / 4-20 mA]     | [TTL Pulse]           | [Modbus / Ethernet]
             v                         v                        v                       v
+---------------------------------------------------------------------------------------------------+
|                        CENTRALIZED DATA ACQUISITION SYSTEM (DAQ)                                  |
|  - Simultaneous 24-bit multi-channel sampling (fs ≥ 100 Hz) & hardware anti-aliasing filtering    |
|  - Steady-state time-averaging window (Δt = 30–60 s; extended ≥ 60 s in the stall region)         |
+-------------------------------------------------+-------------------------------------------------+
                                                  |
                                                  v
+---------------------------------------------------------------------------------------------------+
|                       POST-PROCESSING & DATA REDUCTION (Python / MATLAB)                          |
|  1. Ambient moist air density ρa(Pa, Ta, φ) & dynamic viscosity μ(ta) computation (ρnoz ≈ ρa)     |
|  2. Iterative ISO 5801 nozzle discharge coefficient (Ci) & volumetric flow rate (Q) solver        |
|  3. Fan Affinity Laws normalization to rated speed (N0) and standard air density (ρ0 = 1.2 kg/m³) |
|  4. Overall wire-to-air static efficiency evaluation: ηs = (Q0 · Δps,0) / Pe,0                     |
+---------------------------------------------------------------------------------------------------+

```

### Table 2. Instrumentation Selection, Specifications, and Technical Rationale (ISO 5801 Category A)

| Physical Parameter | Symbol | Proposed Instrument | Specifications & Technical Rationale (ISO 5801 & Test Rig Alignment) |
| :--- | :---: | :--- | :--- |
| **Barometric pressure** | $P_a$ | Digital piezoresistive absolute barometer | **Range:** $800 - 1100\text{ hPa}$; **Accuracy:** $\pm 0.3\text{ hPa}$ ($\pm 30\text{ Pa}$).<br>**Rationale:** Installed externally in the laboratory test environment to determine ambient air density ($\rho$) and provide the atmospheric reference baseline for gauge static pressure measurements. |
| **Ambient air temperature** | $T_a$ ($t_a$) | 4-wire Class A Pt100 RTD probe | **Range:** $-10^\circ\text{C}$ to $+60^\circ\text{C}$; **Accuracy:** $\pm 0.15^\circ\text{C}$ (per IEC 60751).<br>**Rationale:** Placed externally near the fan intake plane (as shown in the test bench schematic) to evaluate moist air density ($\rho$) and dynamic viscosity ($\mu$). For low-power wall-mounted fans, motor heat dissipation into the airstream is negligible ($\rho_{\text{noz}} \approx \rho_a$). |
| **Relative humidity** | $\phi$ | Capacitive thin-film polymer hygrometer | **Range:** $0 - 100\%\text{ RH}$; **Accuracy:** $\pm 1.5\%\text{ RH}$.<br>**Rationale:** Mounted alongside the external ambient temperature and pressure probes to compute partial water-vapor pressure and correct moist air density per ISO 5801. |
| **Fan static pressure rise** | $\Delta p_s$ | Differential capacitive pressure transducer + Piezometric ring | **Range:** $0 - 1000\text{ Pa}$ (bidirectional); **Accuracy:** $\pm 0.25\%\text{ FS}$ ($\pm 2.5\text{ Pa}$).<br>**Rationale:** Connected to a 4-tap piezometric manifold (spaced at $90^\circ$ around **Chamber 1**, downstream of the settling screens at standardized ISO 5801 axial spacing) and referenced to ambient pressure ($P_a$) to obtain uniform gauge static pressure. |
| **Nozzle differential pressure** | $\Delta p_{\text{noz}}$ | High-precision differential micro-manometer | **Range:** $0 - 2500\text{ Pa}$; **Accuracy:** $\pm 0.2\%\text{ FS}$.<br>**Rationale:** Measures the static pressure drop across the **multi-nozzle partition wall** between Chamber 1 and Chamber 2. High accuracy at low $\Delta p$ minimizes volumetric flow-rate uncertainty ($u_Q / Q \propto \frac{1}{2} u_{\Delta p} / \Delta p$). |
| **Rotational speed** | $N$ | Non-contact optical laser tachometer | **Range:** $10 - 10\,000\text{ rpm}$; **Accuracy:** $\pm 0.05\% + 1\text{ digit}$ (TTL pulse output).<br>**Rationale:** Positioned at the inlet plane focusing on a reflective strip on the rotor hub without introducing mechanical drag. Essential to capture asynchronous motor slip in S&P HCFB/HCFT units and normalize operating points to $N_0$. |
| **Electrical input power** | $P_e$ | True-RMS wattmeter / 3-phase & 1-phase power analyzer | **Bandwidth:** $\text{DC} - 100\text{ kHz}$; **Accuracy:** $\pm 0.1\%\text{ reading}$.<br>**Rationale:** Connected directly to the integrated motor supply (consistent with compact motor-impeller units where shaft decoupling is not feasible). Measures active power ($W$), $V$, $I$, and $\cos\varphi$ to compute overall *wire-to-air* static efficiency ($\eta_s = Q \cdot \Delta p_s / P_e$) per ISO 5801. |
| **Signal conditioning & logging** | $-$ | Multi-channel simultaneous-sampling DAQ chassis | **Resolution:** 24-bit ADC; **Sampling rate:** $\ge 100\text{ Hz}$ per channel.<br>**Rationale:** Synchronous multi-channel acquisition eliminates phase lag between fluctuating pressures ($\Delta p_s, \Delta p_{\text{noz}}$) and speed ($N$), enabling extended time-averaging ($\ge 60\text{ s}$) when traversing the aerodynamic stall region.

## 5.5 Application of ISO 5801:2019 to the Axial Fan

### 5.5.1 Test Rig Layout: Plenum Chamber Configuration

In accordance with **ISO 5801:2019** (*Fans — Performance testing using standardized airways*), wall-mounted helicoidal fans designed to operate without inlet or outlet ductwork must be evaluated under **Installation Category A (Free Inlet, Free Outlet)**. For the selected unit—a **7-blade wall-mounted axial fan (S&P COMPACT HCFB/HCFT Series, nominal impeller diameter $D = 0.630\text{ m}$)**—a **discharge-side multi-nozzle plenum chamber** is adopted. This configuration replicates unobstructed atmospheric intake and discharge conditions while allowing controlled modulation of the system resistance across the full operating envelope, from shut-off ($Q = 0\text{ m}^3/\text{s}$) to free delivery ($\Delta p_s = 0\text{ Pa}$).

#### Specimen Reference Specifications & Scaling Baseline

All geometric dimensions of the plenum chamber, flow-conditioning screens, and metering nozzles are scaled directly from the nominal rotor diameter ($D = 0.630\text{ m}$) and maximum rated throughput ($Q_{\max} = 17\,230\text{ m}^3/\text{h} = 4.786\text{ m}^3/\text{s}$) of the test specimen:

| Reference Parameter | Symbol | Design Value | Sizing Impact on Test Rig |
| :--- | :---: | :---: | :--- |
| **Nominal impeller diameter** | $D$ | $0.630\text{ m}$ | Defines the equivalent chamber hydraulic diameter ($D_c$) and minimum axial spacing lengths. |
| **Number of rotor blades** | $Z$ | $7$ | Governs the blade passing frequency ($BPF = \frac{N \cdot Z}{60} = 161\text{ Hz}$ at $1380\text{ rpm}$) for DAQ anti-aliasing filter cutoff selection. |
| **Total unit mass** | $m_{\text{fan}}$ | $25\text{ kg}$ | Requires a reinforced front mounting bulkhead with elastomeric isolation gaskets to prevent structural vibration transmission. |
| **Nominal electrical input power** | $P_{e,0}$ | $1573\text{ W}$ | Establishes the current/power range of the True-RMS analyzer and confirms negligible air heating ($\rho_{\text{noz}} \approx \rho_a$). |
| **Maximum rotational speed** | $N_0$ | $1380\text{ rpm}$ | Corresponds to a blade tip peripheral speed $U = \frac{\pi D N_0}{60} = 45.52\text{ m/s}$ ($4$-pole asynchronous motor with slip). |
| **Maximum volumetric flow rate** | $Q_{\max}$ | $4.786\text{ m}^3/\text{s}$ ($17\,230\text{ m}^3/\text{h}$) | Dictates the total open throat area required in the multi-nozzle bulkhead and the capacity of the auxiliary booster fan. |

---

#### Standardized Plenum Geometry & Dimensional Layout

Per **ISO 5801:2019** guidelines for chamber test benches, the cross-sectional area of the plenum ($A_c$) must be sufficiently large relative to the fan discharge area ($A_{\text{fan}} = \frac{\pi}{4} D^2 = 0.3117\text{ m}^2$) so that the mean axial velocity inside the settling zone remains below $2\text{ m/s}$ (rendering internal dynamic pressure negligible, $\frac{1}{2}\rho v_c^2 < 2.5\text{ Pa}$).

Adopting a square cross-section chamber with side width $W_c = 2.00\text{ m}$ (equivalent hydraulic diameter $D_c = 2.00\text{ m}$, cross-sectional area $A_c = 4.00\text{ m}^2$):
* **Area Ratio Check:** $\dfrac{A_c}{A_{\text{fan}}} = \dfrac{4.00}{0.3117} = 12.83 \ge 10$ (satisfies ISO 5801 low-velocity plenum criterion).
* **Maximum Plenum Velocity:** At $Q_{\max} = 4.786\text{ m}^3/\text{s}$, the mean chamber velocity is $v_c = \frac{4.786}{4.00} = 1.20\text{ m/s}$ (dynamic pressure $\approx 0.86\text{ Pa}$), ensuring that wall piezometric taps directly register true static pressure rise ($\Delta p_s$).

![Test_Bench_Dimensions](images/E5_5_Test_Bench_Layout_Dimensions.jpeg)

#### Zone-by-Zone Compliance Details (ISO 5801:2019)

1. **Inlet Boundary & Mounting Bulkhead ($x = 0$):**
   * The square mounting plate of the $630\text{ mm}$ fan is bolted flush onto the exterior face of the rigid front wall using closed-cell neoprene sealing strips to guarantee zero air leakage.
   * A clear hemispherical intake zone with a minimum radius of $2D = 1.26\text{ m}$ (and no walls or obstructions within $3D = 1.89\text{ m}$ axially upstream) is maintained in the laboratory so the bell-mouth inlet draws undisturbed quiescent air at atmospheric pressure ($P_a$).
   * The optical laser tachometer ($N$) is mounted on a rigid tripod outside the intake stream (off-axis at $30^\circ$) aimed at a reflective marker on the rotor hub to avoid aerodynamic interference.

2. **Jet Expansion & Settling Screens Zone ($L_1 = 3.00\text{ m}$, $L_2 = 2.00\text{ m}$):**
   * Downstream of the rotor discharge, an unobstructed expansion length ($L_1 = 1.5\,D_c = 3.00\text{ m}$) allows the high-momentum helicoidal jet ($v_{\text{jet}} \approx 15.4\text{ m/s}$ at $Q_{\max}$) to diffuse before encountering the flow straighteners.
   * Three perforated steel settling screens (`S1`, `S2`, `S3`) spaced $0.20\text{ m}$ apart with open-area porosities of $60\%$, $55\%$, and $50\%$ eliminate residual swirl and homogenize the axial velocity profile.
   * At distance $L_2 = 1.0\,D_c = 2.00\text{ m}$ downstream of `S3` (and $L_3 = 0.5\,D_c = 1.00\text{ m}$ upstream of the nozzle bulkhead), four flush wall pressure taps spaced at $90^\circ$ around the chamber perimeter are interconnected into a **piezometric ring** to measure $\Delta p_s$ relative to $P_a$.

3. **Multi-Nozzle Metering Partition ($x = 6.00\text{ m}$):**
   * An airtight intermediate partition houses an array of **five standardized ISO 5801 long-radius elliptical nozzles** (e.g., two $\varnothing 250\text{ mm}$, two $\varnothing 180\text{ mm}$, and one $\varnothing 125\text{ mm}$ nozzle).
   * At $Q_{\max} = 4.786\text{ m}^3/\text{s}$, opening all five nozzles provides a combined throat area $A_{\text{total}} = 0.1613\text{ m}^2$, yielding a throat velocity of $v_{\text{noz}} \approx 29.7\text{ m/s}$ and a differential pressure $\Delta p_{\text{noz}} \approx 540\text{ Pa}$ (well within the $0 - 2500\text{ Pa}$ high-accuracy range of the micro-manometer).
   * As the test progresses toward lower flow rates ($Q \rightarrow 0$), nozzles are sequentially sealed with airtight rubber plugs to keep $\Delta p_{\text{noz}} \ge 50\text{ Pa}$ and maintain throat Reynolds numbers $Re_d > 2 \times 10^4$, preserving low measurement uncertainty across the entire curve.

4. **Discharge Plenum & Auxiliary Booster System ($L_4 = 3.00\text{ m}$):**
   * Chamber 2 ($L_4 = 1.5\,D_c = 3.00\text{ m}$) collects the flow exiting the nozzles and houses the downstream piezometric ring for $\Delta p_{\text{noz}}$ measurement.
   * To overcome the cumulative parasitic pressure drop of the three settling screens and metering nozzles ($\Delta p_{\text{loss}} \approx 650\text{ Pa}$ at $Q_{\max}$), a variable-frequency drive (VFD) **auxiliary booster fan** coupled with a motorized **conical throttling damper** is installed at the exhaust outlet.
   * By simultaneously adjusting the booster fan VFD frequency and the throttling valve opening, the system precisely sets **10 to 12 steady-state operating points** spanning from true free delivery ($\Delta p_s = 0\text{ Pa}$ at $Q \approx 17\,230\text{ m}^3/\text{h}$) through the Best Efficiency Point (BEP) and aerodynamic stall region down to full shut-off ($Q = 0\text{ m}^3/\text{h}$).

### 5.5.2 Performance Correction and Scaling (Similarity)

Because the induction motor speed of the axial fan (S&P HCFB/HCFT Ø 630 mm, 4-pole asynchronous motor) varies slightly under load during testing due to electromagnetic slip ($\Delta N \approx 20\text{–}40\text{ rpm}$ between free delivery and shut-off), **ISO 5801:2019** requires all measured points to be rescaled to a constant nominal reference speed $N_0 = 1380\text{ rpm}$. 

By applying the turbomachinery affinity and similarity relations at a constant fluid density $\rho$, each experimental point is normalized as follows:

$$Q_0 = Q \cdot \left( \frac{N_0}{N} \right) \quad \mathbf{(9)}$$

$$Y_0 = Y \cdot \left( \frac{N_0}{N} \right)^2 \quad \mathbf{(10a)}$$

$$\Delta p_{0,0} = \Delta p_0 \cdot \left( \frac{N_0}{N} \right)^2 \quad \mathbf{(10b)}$$

$$\Delta p_{s,0} = \Delta p_s \cdot \left( \frac{N_0}{N} \right)^2 \quad \mathbf{(10c)}$$

$$P_{m,0} = P_m \cdot \left( \frac{N_0}{N} \right)^3 \quad \mathbf{(11)}$$

$$\eta_{s,0} = \eta_s \quad \mathbf{(12)}$$

#### Analytical Justification & Constraints:
* **Pressure and Specific Energy Relationship:** Equation **(10b)** directly follows from **(10a)** since specific mechanical energy is defined as $Y = \Delta p_0 / \rho$, and the air density $\rho$ is invariant under speed rescaling during the test run. For Installation Category A, the fan static pressure rise $\Delta p_{s,0}$ is scaled identically in **(10c)**.
* **Power Scaling:** Equation **(11)** accounts for the cubic dependence of mechanical power absorbed by the impeller on the rotational speed ($P_m \propto N^3$). For motor-integrated commercial testing where electrical input power $P_e$ is monitored directly via the True-RMS wattmeter, $P_{e,0} = P_e \cdot (N_0 / N)^3$ is used to determine wire-to-air consumption.
* **Efficiency Invariance:** Equation **(12)** states that overall efficiency is invariant under small speed corrections ($\pm 3\%$), assuming the Reynolds number shift does not alter the boundary layer transition on the 7 aerofoil blades.

Rescaled points are then utilized to construct the definitive performance curves of the axial fan at the reference speed $N_0 = 1380\text{ rpm}$:
1. **Total pressure rise** $\Delta p_{0,0}$ (and static pressure rise $\Delta p_{s,0}$) versus volumetric flow rate $Q_0$.
2. **Absorbed mechanical power** $P_{m,0}$ (or electrical input power $P_{e,0}$) versus volumetric flow rate $Q_0$.
3. **Static and overall efficiency** $\eta_{s,0}$ (wire-to-air) versus volumetric flow rate $Q_0$.


BIBLIO (temp)

(Effect of Two- and Three-Dimensionally Designed Guide Vanes with Different Camber Length on Static Pressure Recovery of a Wall-Mounted Axial Fan) - https://www.mdpi.com/2227-9717/9/9/1595#Experimental_Validation_a5

(Diseño y construcción de un banco de pruebas de ventilador axial para los laboratorios de la Universidad Santo Tomás Seccional Tunja) - https://dialnet.unirioja.es/descarga/articulo/10104442.pdf

ISO 5801