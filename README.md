# Design and Implementation of a 9×512 SRAM Row Decoder using Dynamic NOR Logic

## Project Overview

This project focuses on the design and implementation of a high-speed and area-efficient **9×512 SRAM Row Decoder** using **Dynamic NOR Logic** techniques. The decoder was designed to achieve improved speed, lower power consumption, and reduced transistor count compared to conventional static CMOS decoder architectures.

The project includes complete transistor-level schematic design, transistor sizing optimization, pre- and post-layout simulations, custom layout implementation, DRC/LVS verification, and performance analysis across multiple PVT corners.

Dynamic logic techniques such as precharge-evaluate operation, keeper transistor integration, and optimized footer sizing were used to enhance decoder performance and robustness for SRAM memory applications.

---

# Objectives

The main objectives of this project were:

* Design a **9×512 SRAM Row Decoder** using Dynamic NOR Logic.
* Achieve:

  * High-speed operation
  * Reduced propagation delay
  * Lower power consumption
  * Area-efficient implementation
* Perform transistor sizing optimization for reliable operation.
* Verify functionality through simulation and layout verification flows.
* Analyze decoder performance under multiple process-voltage-temperature (PVT) corners.

---

# SRAM Row Decoder Architecture

## Decoder Functionality

The row decoder is responsible for selecting one wordline among 512 rows in an SRAM array based on a 9-bit input address.

### Decoder Configuration

* Input Address Bits: **9**
* Output Wordlines: **512**
* Decoder Structure:

  * Hierarchical decoding approach
  * 3×8 pre-decoder stages
  * Dynamic NOR evaluation stages

The hierarchical structure helps reduce:

* Fan-in complexity
* Delay
* Area overhead
* Power consumption

---

# Dynamic NOR Logic Design

## Dynamic Logic Principle

The decoder is implemented using **Dynamic NOR Logic**, which operates in two phases:

### 1. Precharge Phase

* Dynamic nodes are precharged to logic HIGH.
* Controlled using clocked PMOS transistors.

### 2. Evaluation Phase

* Depending on the input combination, selected dynamic nodes discharge through NMOS evaluation networks.
* Only the selected output line transitions LOW/HIGH based on decoder logic.

---

# Advantages of Dynamic NOR Logic

Compared to static CMOS implementation, Dynamic NOR logic offers:

* Faster switching speed
* Reduced transistor count
* Lower silicon area
* Higher integration density
* Improved decoder performance for SRAM applications

---

# Circuit Design and Sizing

## Schematic Design

The following blocks were designed at transistor level:

* 3×8 Decoder
* Dynamic NOR Gates
* Dynamic Inverters
* Precharge and Evaluation Circuits
* Footer Devices
* Keeper Circuits

## Transistor Sizing

Special focus was given to transistor sizing to optimize:

* Propagation delay
* Noise immunity
* Charge sharing effects
* Leakage current
* Dynamic power

Proper sizing of footer transistors and keeper devices helped maintain:

* Signal integrity
* Stable dynamic node operation
* Reliable high-speed evaluation

---

# Simulation and Analysis

## Pre-ELDO Simulations

Extensive simulations were performed before layout implementation to validate functionality and timing behavior.

### Parameters Analyzed

* TPLH (Low-to-High Delay)
* TPHL (High-to-Low Delay)
* Leakage Current
* Static Power Consumption
* Dynamic Power Consumption

---

# PVT Corner Analysis

The decoder was tested across multiple PVT corners to ensure robust operation under varying environmental and manufacturing conditions.

## Simulated PVT Conditions

* FF, 1.32V, 125°C
* SS, 1.08V, 125°C
* SS, 1.08V, 25°C
* SS, 1.08V, -40°C
* TT, 1.2V, 25°C
* FF, 1.32V, -40°C

## Key Observations

* Propagation delays remained consistent across corners.
* Leakage current varied significantly with process and temperature conditions.
* Dynamic power remained within acceptable limits.
* Dynamic NOR logic demonstrated stable high-speed performance under all tested conditions.

---

# Monte Carlo Simulations

Monte Carlo simulations were performed to evaluate:

* Process variation sensitivity
* Robustness of dynamic nodes
* Reliability of timing behavior

The simulations confirmed stable operation and good tolerance against manufacturing variations.

---

# Layout Design

## Custom Layout Implementation

Complete custom layouts were designed for:

* 3×8 Decoder
* Dynamic NOR Gates
* Dynamic Inverters

## Layout Optimization Goals

* Area minimization
* Reduced parasitic capacitances
* Improved routing efficiency
* Better matching and symmetry

---

# Verification

## DRC Verification

The layouts were verified to be:

* DRC Clean
* Free from spacing and width violations

## LVS Verification

LVS checks confirmed:

* Correct schematic-to-layout matching
* Accurate transistor connectivity

---

# Performance Highlights

The proposed dynamic NOR-based decoder achieved:

* High-speed operation
* Reduced area compared to static CMOS decoders
* Lower transistor count
* Improved power efficiency
* Reliable operation across PVT corners

The use of dynamic logic significantly improved decoder performance for SRAM memory applications.

---

# Challenges Faced

During the implementation process, several practical design challenges were encountered:

* Managing charge leakage in dynamic nodes
* Preventing charge sharing effects
* Maintaining signal integrity during evaluation
* Optimizing transistor sizing for speed and stability
* Balancing power consumption and delay
* Handling layout-level routing complexity

These issues were addressed using:

* Keeper transistors
* Proper transistor sizing
* Iterative simulation and optimization

---

# Future Scope

Possible future improvements include:

* Further reduction in dynamic power consumption
* Advanced low-leakage techniques
* Clock optimization for dynamic circuits
* Integration with complete SRAM architectures
* Exploration of domino logic-based decoders
* Improved robustness against process variations

---

# Tools & Technologies Used

* Cadence Virtuoso
* ELDO Simulator
* CMOS Custom Layout Design
* Dynamic Logic Design
* SRAM Memory Architecture
* DRC/LVS Verification Flow

---

# Learning Outcomes

This project provided practical experience in:

* Dynamic CMOS logic design
* SRAM decoder architecture
* High-speed VLSI circuit design
* Custom layout implementation
* PVT and Monte Carlo analysis
* Timing and power optimization
* Verification methodologies in VLSI design

---


* Amit Kumar Ratrey
* Mohammad Umar
