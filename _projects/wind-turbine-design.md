---
layout: project
title: Wind Turbine Design Project
description: Design and testing of small wind turbine
technologies: [Python, Fusion 360, Wind Tunnels]
image: /assets/images/turbine_in_tunnel.png
---


## Project Overview

A small team of engineering students and I designed, built, and tested the blades for a small wind turbine. The blades were designed for a site where wind speed follows a Weibull probability distribution, a model that has historically approximated wind conditions well at many locations.

## Design Process

We selected a design operating point of 10 m/s wind speed and 1500 rpm rotor speed. From these values, we calculated the relative air velocity vector along the length of the blade. Each cross-section was pitched so that its angle of attack maximized the lift-to-drag ratio. Because the blade's tangential velocity increases with distance from the hub, the pitch angle decreases along the span, which gives the blade its twist. We used a cambered airfoil (NACA 4412) to further increase the lift-to-drag ratio. The blade was modeled in Fusion 360 by lofting between evenly spaced airfoil profiles.

<img src="{{ '/assets/images/wind_turbine_cad.png' | relative_url }}" alt="Wind turbine blade CAD" style="max-width: 100%; height: auto;">

*Figure 1: CAD model of wind turbine blade.*

## Testing Summary

The rotor was mounted on a vertical test stand with a torque brake and placed in the center of a wind tunnel test section. Starting near zero applied torque, we increased the brake torque in small increments. At each equilibrium rotor speed, we took three power measurements. Power rose as torque increased and rotor speed fell, peaked, and then dropped slightly before the rotor stalled because the aerodynamic torque could no longer overcome the brake. Peak power was between 27% and 42% of the Betz limit, and peak power scaled with the wind speed to about the 3.5 power, a steeper increase compared to the ideal cubic relationship.

<img src="{{ '/assets/images/power-curves-all.png' | relative_url }}" alt="Power curves for four wind speeds" style="max-width: 100%; height: auto;">

*Figure 2: Power as a function of angular velocity for four wind speeds.*

## My Contribution

I wrote the script that computed the relative air velocity along the blade and the resulting aerodynamic and centrifugal loads. I also wrote the test procedure and ran the wind tunnel experiment. During testing, I used a LabVIEW virtual instrument to control the torque brake and to automatically stop the test under unsafe operating conditions.
