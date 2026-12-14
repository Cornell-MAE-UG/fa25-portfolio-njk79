---
layout: project
title: "MAE 4272 - Wind Turbine Blade Design"
description: "Aerodynamic design, structural analysis, and experimental testing of a small-scale wind turbine."
technologies: [Fusion 360, MATLAB, Excel, Aerodynamics, Experimental Testing, 3D Printing]
image: assets/images/wind-turbine-CAD.png
---

## Project Overview

As part of MAE 4272: Fluids and Heat Transfer Laboratory at Cornell University, my team designed, manufactured, and experimentally tested a small-scale wind turbine to maximize power extraction under geometric, structural, and operational constraints. Our objective was to improve the aerodynamic performance of an existing turbine blade (Blade #7) while remaining compatible with the laboratory's wind tunnel and testing equipment.

## Design Process

Our team selected the HAM-STD HS1-708 airfoil after comparing its aerodynamic characteristics with the NACA 4412 airfoil used in Blade #7. At a Reynolds number of 50,000, the selected airfoil exhibited a 28.1% higher maximum lift-to-drag ratio. Using blade element momentum (BEM) theory, we developed a tapered and twisted blade geometry with a 6-inch span and a target angle of attack of 7.25°. The blade was modeled in Fusion 360, evaluated for structural loading and geometric constraints, and 3D printed using Grey Accura 25 resin.

<div style="display: flex; flex-wrap: wrap; gap: 20px; justify-content: center; margin: 25px 0;">
  <figure style="flex: 1 1 280px; margin: 0; text-align: center;">
    <img src="{{ '/assets/images/wind-turbine-CAD.png' | relative_url }}" alt="Final wind turbine blade CAD model" style="width: 100%; border-radius: 6px;">
    <figcaption style="font-size: 0.9em; margin-top: 8px;">Final CAD model illustrating blade taper and twist.</figcaption>
  </figure>
  <figure style="flex: 1 1 280px; margin: 0; text-align: center;">
    <img src="{{ '/assets/images/wind-turbine-assembly.png' | relative_url }}" alt="Assembled three-blade wind turbine" style="width: 100%; border-radius: 6px;">
    <figcaption style="font-size: 0.9em; margin-top: 8px;">Manufactured and assembled three-blade rotor.</figcaption>
  </figure>
</div>

## Experimental Testing and Results

We evaluated the turbine in a wind tunnel by varying the applied brake torque and recording rotational speed and torque to generate power curves. At a wind speed of 4.44 m/s, our design produced 0.859 W, more than twice the baseline blade's peak power of 0.417 W at a comparable wind speed. Our highest recorded power was 1.99 W at 5.47 m/s, nearly reaching the experimental apparatus's 2 W power limit. An initial failure at the hub attachment also highlighted the importance of accounting for localized stress concentrations during structural analysis.

<figure style="text-align: center; margin: 25px 0;">
  <img src="{{ '/assets/images/wind-turbine-results.png' | relative_url }}" alt="Experimental power curve comparison with Blade 7" style="width: 100%; max-width: 750px; border-radius: 6px;">
  <figcaption style="font-size: 0.9em; margin-top: 8px;">Experimental power curves comparing our turbine design with the baseline Blade #7.</figcaption>
</figure>

## My Contribution

I contributed to the evaluation of aerodynamic design choices, including airfoil selection and blade geometry, and used MATLAB to analyze experimental data and generate power curves comparing our design with Blade #7. I also contributed to the technical documentation and presentation of our design rationale, experimental performance, and opportunities for further improvement.

---

## Final Technical Report

<a href="{{ '/assets/pdfs/MAE-4272-Final-Report.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">View the Full Technical Report (PDF)</a>
