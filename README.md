# fpga-fuzzy-vf-induction-motor
Developed a fuzzy logic control for induction motor
# Fuzzy Logic V/f Speed Control of 3-Phase Induction Motor (FPGA)

**What it does:** Replaces a conventional PI controller with a 49-rule 
Mamdani Fuzzy Inference System for closed-loop speed control of a 
3-phase induction motor via Volts-per-Hertz (V/f) method.

**The technical challenge:** Implementing real-time fuzzy computation 
on FPGA hardware fast enough to generate precise PWM pulses for an 
industrial inverter, without floating-point units.

**Tech used:** VHDL · Xilinx Vivado · Danfoss Industrial Inverter · 
MATLAB Simulink · FPGA (Xilinx)

## How it works
- Designed a 49-rule Mamdani FIS with speed error and error-rate as 
  inputs; output drives the V/f ratio for PWM generation
- Implemented BRAM-based 2D lookup table for single-cycle fuzzy 
  computation, eliminating iterative rule evaluation at runtime
- Custom phase-wrapping mechanism ensures continuous sine reference 
  generation across full 0–50Hz speed range
- Exponential low-pass filter suppresses derivative noise in the 
  error-rate input channel
- Anti-windup protection prevents integrator saturation during 
  load transients

## Results
- Faster transient response vs conventional PI under step load changes 
  (Simulink-validated)
- Single-cycle fuzzy output computation achieved on FPGA fabric
- Successfully interfaced with Danfoss industrial inverter via PWM 
  signal chain


