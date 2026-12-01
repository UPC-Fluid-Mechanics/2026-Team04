### Release 1 - Design

For the area of design on this project, we'll go through the different design modules seen in class, defining and specifying every variable necessary to make the design of our axial fan.

## D1 - Fundamentals and dimensional analysis

This first chapter, was meant to determine these three basic principles about our fan:

State diameter, rotational speed, flow rate, pressure head, absorbed power
Estimate mean axial velocity and tangential component of air velocity in the trailing edge according to Euler equation (assume efficiency)
Estimate dimensionless coefficients and locate the fan in the Cordier diagram

In the release_0, we defined the following parameters:

D = 0,63 m
N = 1400 rpm or 146,6 rad/s
Q = 17000 m^3/h or 4,722 m^3/s
Power P = 1700 W

If we use the full disk area as a first area, we can obtain the average axial air speed:

$$ A = pi·D^2/4 = 0,312m^2 ; Cx = Q/A = 15,2 m/s $$  

Then, the speed at the tip of our fan is:

$$ Utip = w·D/2 = 46,2 m/s