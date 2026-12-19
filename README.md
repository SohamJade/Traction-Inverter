# Cost-Optimized Traction Inverter for Electric Mobility Applications

![MATLAB](https://img.shields.io/badge/MATLAB-Simulink-orange)
![KiCad](https://img.shields.io/badge/PCB-KiCad-blue)
![Domain](https://img.shields.io/badge/Domain-Power%20Electronics-green)
![Motor](https://img.shields.io/badge/Motor-BLDC-red)
![Patent](https://img.shields.io/badge/Patent-Published-success)

## Project Overview

This project focuses on the design and development of a 
cost-optimized traction inverter for low-voltage electric 
mobility applications, particularly mobility devices for 
individuals with disabilities.

The proposed system converts a 24 V DC supply into a 
controlled three-phase output to drive a Brushless DC 
(BLDC) motor.

The system integrates a three-phase Voltage Source Inverter 
(VSI), Hall sensor-based six-step commutation, PWM switching, 
and Improved Fast Terminal Sliding Mode Control (IFTSMC) 
for motor speed regulation.

The project includes MATLAB/Simulink modelling, schematic 
design, PCB development using KiCad, and hardware waveform 
analysis.

## Objectives

- Design a cost-optimized three-phase traction inverter.
- Develop a low-voltage BLDC motor drive system.
- Implement Hall sensor-based six-step commutation.
- Study IFTSMC-based motor speed regulation.
- Analyse system behaviour under varying load conditions.
- Design a compact PCB using KiCad.
- Evaluate inverter switching behaviour through hardware testing.

## Technical Specifications

| Parameter | Specification |
|---|---|
| Input Voltage | 24 V DC |
| Motor Type | Brushless DC Motor (BLDC) |
| Inverter Topology | Three-Phase Two-Level VSI |
| Switching Devices | Six N-Channel MOSFETs |
| DC-Link Capacitance | Approximately 1000 µF |
| Commutation | Hall Sensor-Based Six-Step |
| Switching Technique | PWM |
| Speed Control | IFTSMC |
| Simulation Software | MATLAB/Simulink |
| PCB Design Software | KiCad |
| Application | Low-Voltage Electric Mobility |

## System Architecture

The system consists of the following functional blocks:

1. 24 V DC power supply
2. DC-link capacitor
3. Three-phase MOSFET-based voltage source inverter
4. Gate driver circuit
5. Hall sensor feedback
6. BLDC motor
7. Speed control algorithm

## Working Principle

The DC input is supplied to a three-phase inverter 
consisting of six MOSFETs arranged in three half-bridge 
configurations.

Hall sensors provide rotor position information, which 
determines the appropriate switching sequence for six-step 
commutation.

PWM signals regulate the effective voltage applied to 
the motor. The IFTSMC algorithm is used in the control 
model to improve speed regulation under varying load 
conditions.

The inverter generates a controlled three-phase output 
required for BLDC motor operation.

## Control Strategy

Improved Fast Terminal Sliding Mode Control (IFTSMC) 
is employed in the simulation model to study robust 
motor speed regulation.

The control strategy aims to:

- Reduce speed tracking error.
- Improve transient response.
- Improve disturbance rejection.
- Maintain speed under varying load torque.
- Reduce chattering associated with conventional 
  sliding mode control.

## MATLAB/Simulink Simulation

The traction inverter and motor control system were 
modelled using MATLAB/Simulink.

The system was evaluated under the following load 
torque conditions:

| Test Case | Load Torque |
|---|---|
| Case 1 | 1.5 Nm |
| Case 2 | 2 Nm |
| Case 3 | 4.5 Nm |
| Case 4 | 5 Nm |

The simulation analysis focused on motor speed response, 
switching signals and behaviour under load variations.

## Hardware Design and PCB Development

The inverter schematic and PCB layout were developed 
using KiCad.

The hardware design includes:

- Three-phase MOSFET bridge
- Gate driver circuitry
- DC-link capacitor
- Hall sensor feedback interface
- Power and signal routing

PCB design considerations included component placement, 
power trace routing, compactness and manufacturability.

## Hardware Testing

Hardware testing was conducted using an oscilloscope 
to observe inverter switching signals and waveform 
characteristics.

The observations were used to evaluate switching 
behaviour and relative signal timing.

Simulation results and hardware observations are 
documented separately to distinguish model performance 
from experimental validation.

## Cost Optimization

The design focuses on cost optimization through:

- A low-voltage system architecture.
- A conventional six-MOSFET inverter topology.
- Hall sensor-based commutation.
- Integrated PCB design.
- Use of open-source PCB design software.

## Tools and Technologies

- MATLAB
- Simulink
- KiCad
- Power MOSFETs
- Hall Sensors
- PWM
- BLDC Motor Control
- Oscilloscope

## Patent Publication

**Patent Title:** Cost-Optimized Intelligent Traction 
Inverter System for Brushless DC Motor Driven Mobility 
Devices

**Application Number:** 202621081511 A

**Publication Date:** 21 August 2026

**Applicant:** Symbiosis International (Deemed University)

**Status:** Published Patent Application

## Research Paper

A research paper based on this project was submitted 
to the IEEE Conference and is currently under review

## Future Scope

- Real-time implementation and validation of advanced 
  speed control algorithms.
- Regenerative braking integration.
- Thermal management optimization.
- Inverter efficiency measurement.
- Overcurrent and overvoltage protection improvements.
- Extended testing under practical mobility conditions.
- Further component-level cost optimization.
