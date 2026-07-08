# Four-Bar Mechanism Kinematic Analysis

> **A MATLAB-assisted analytical and experimental investigation of a four-bar linkage using vector-loop kinematics and high-speed motion tracking.**

---

## Overview

This project investigates the kinematic behaviour of a planar four-bar mechanism by combining analytical modelling with experimental validation.

The analytical model is developed using vector-loop equations, trigonometric relationships, and rigid-body velocity analysis to determine the angular velocity of the coupler and the velocity of its centre of mass.

Experimental validation is performed using a LEGO-based four-bar mechanism driven at constant crank speed. High-speed video (**211 FPS**) is analysed using **Tracker Online** to extract motion data, which is then compared against analytical predictions.

---

## Objectives

- Derive the complete kinematic model of a four-bar linkage using vector-loop equations.
- Compute link orientations for multiple crank positions.
- Determine the angular velocity of the coupler.
- Determine the velocity of the coupler's centre of mass.
- Validate analytical predictions using experimental motion tracking.
- Quantify agreement between analytical and experimental results.

---

## Experimental Setup

The experimental apparatus consists of:

- LEGO four-bar linkage
- LEGO motor providing approximately constant crank speed
- High-speed (**211 FPS**) video recording
- Tracker Online software for motion extraction
- MATLAB for analytical calculations
- Python for data processing and visualization

<p align="center">
  <img src="figures/setup.png" width="650">
</p>

---

## Analytical Methodology

The analytical solution follows the standard vector-loop formulation for planar mechanisms.

### Geometric Analysis

For each crank angle,

- Vector-loop equations are solved.
- Link orientations are obtained using the cosine rule.
- Unknown angles are computed analytically.

### Velocity Analysis

Rigid-body velocity relations are then applied to obtain

- Crank velocity
- Coupler angular velocity
- Rocker angular velocity
- Velocity of the coupler centre of mass

The governing equations are solved for multiple crank positions covering one complete revolution.

---

## Experimental Methodology

The physical mechanism is operated at nearly constant crank speed.

The motion is recorded using a **211 FPS** high-speed camera.

Tracker Online is then used to obtain

- Crank angle
- Coupler angle
- Angular velocities
- Centre-of-mass velocity

These measurements are synchronized with the analytical crank positions for comparison.

---

## Results

The analytical predictions show strong agreement with experimental observations.

The comparison includes

- Angular velocity of the coupler
- Velocity of the coupler centre of mass
- Crank angle evolution
- Time histories of the mechanism

Representative plots are shown below.

### Angular Velocity

<p align="center">
<img src="figures/angular_velocity_vs_time.png" width="600">
</p>

---

### Coupler Angular Velocity

<p align="center">
<img src="figures/angular_velocity_coupler_vs_time.png" width="600">
</p>

---

### Coupler Centre of Mass Velocity

<p align="center">
<img src="figures/velocity_com_coupler_vs_time.png" width="600">
</p>

---

### Experimental vs Analytical Coupler Velocity

<p align="center">
<img src="figures/Vcm_coupler_vs_crank.png" width="600">
</p>

---

### Experimental vs Analytical Coupler Angular Velocity

<p align="center">
<img src="figures/coupler_vs_crank.png" width="600">
</p>

---

## Repository Structure

```
Four-Bar-Mechanism-Kinematic-Analysis
│
├── data/
├── figures/
├── report/
├── video/
│
├── LICENSE
└── README.md
```

---

## Key Outcomes

- Developed a complete analytical model of a four-bar mechanism using vector-loop kinematics.
- Experimentally validated analytical predictions using high-speed motion tracking.
- Compared analytical and experimental values of coupler angular velocity and centre-of-mass velocity.
- Identified practical sources of deviation including motor speed fluctuations, tracking uncertainty, and measurement noise.
- Proposed improvements including encoder-based synchronization and repeated trials for improved accuracy.

---

## Scope for Improvement

- Integrate rotary encoders for precise crank angle measurement.
- Synchronize encoder signals with video acquisition.
- Perform repeated trials with statistical uncertainty analysis.
- Use a higher torque motor to minimize speed fluctuations.
- Extend the framework to acceleration analysis and dynamic force analysis.

---

## Report

The complete derivation, experimental methodology, calculations, and analysis are available in:

```
report/Four_Bar_Mechanism_Report.pdf
```

---

## Demonstration

A video of the experimental setup is available in

```
video/four_bar_experiment.mp4
```

---

## Authors

- Tagalpallewar Abhishek Prashant
- Tanushree Raghavendra Deshmukh
- Sunay Mohit Desai 
- Soni Poojan Deepak 

---

## Acknowledgements

This project was carried out as part of **ME206: Statics and Dynamics** at **IIT Gandhinagar** under the guidance of **Prof. K. R. Jayaprakash**.