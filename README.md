# RTL to GDSII Flow for a RISC-V Application using OpenROAD

**Author:** Syed Waqar Ul Haq — MSc. Information and Communication Technology
**Supervisor:** Mr. Muhammad Sabih
**Institution:** Friedrich-Alexander-Universität Erlangen-Nürnberg (FAU), Technische Fakultät

---

## Table of Contents

1. [Overview](#overview)
2. [Motivation and Background](#motivation-and-background)
3. [Aims and Objectives](#aims-and-objectives)
4. [Technical Background](#technical-background)
   - [What is OpenROAD?](#what-is-openroad)
   - [Parameter Search Space](#parameter-search-space)
   - [Optimal Parameter Search using AutoTuner](#optimal-parameter-search-using-autotuner)
   - [Objective Function — Power, Performance, and Area (PPA)](#objective-function--power-performance-and-area-ppa)
   - [What is X-HEEP?](#what-is-x-heep)
5. [Implementation and Evaluation](#implementation-and-evaluation)
   - [OpenROAD-Flow-Scripts Implementation](#openroad-flow-scripts-implementation)
   - [Result Visualization in OpenROAD GUI](#result-visualization-in-openroad-gui)
   - [AutoTuner Exploration](#autotuner-exploration)
   - [Parameter Tuning Results](#parameter-tuning-results)
   - [Pareto Analysis of Design Metrics](#pareto-analysis-of-design-metrics)
6. [Conclusion](#conclusion)
7. [References](#references)

---

## Overview

This project implements and evaluates a complete **RTL-to-GDSII physical design flow** for a RISC-V-based microcontroller, **X-HEEP**, using the open-source **OpenROAD** toolchain. The work focuses on automated, no-human-in-the-loop design closure, systematic exploration of the physical design parameter space, and multi-objective optimization of **Power, Performance, and Area (PPA)** using hyperparameter tuning techniques.

The project combines three central themes:

- Deploying an open-source RTL-to-GDSII flow for a real RISC-V design (X-HEEP) on the SkyWater SKY130 process design kit (PDK).
- Systematically exploring and reducing a large physical-design parameter space (~125 parameters) using the **AutoTuner** framework.
- Applying multi-objective hyperparameter optimization (Hyperopt / Tree Parzen Estimator) to identify Pareto-optimal design points balancing power, performance, and area.

---

## Motivation and Background

Historically, ASIC design has been constrained by three major barriers: **cost**, **expertise**, and **schedule**. Commercial EDA flows require expensive licenses, large teams of expert engineers, and long, manual design cycles — barriers that have limited hardware innovation to well-resourced organizations.

The emergence of open-source EDA tooling directly addresses these barriers:

- **Schedule barrier:** RTL-to-GDSII turnaround within 24 hours.
- **Expertise barrier:** No-human-in-the-loop automated tapeout flows.
- **Cost barrier:** Fully open-source tooling and process design kits.

This shift was catalyzed by the collaboration between Google and SkyWater, which released the industry's first fully open-source foundry process design kit — **SKY130** (130 nm CMOS) — under an Apache 2.0 license in 2020, enabling academic and independent researchers to design, verify, and tape out silicon without proprietary tool licenses.

<p align="center">
  <img src="images/openroad_rtl2gds_flow.png" alt="OpenROAD RTL-to-GDSII flow stages" width="850"/>
  <br/>
  <em>Figure 1 — OpenROAD-flow-scripts: stages and sub-steps of the RTL-to-GDSII flow.</em>
</p>

---

## Aims and Objectives

The project sets out to:

- Implement the X-HEEP RISC-V microcontroller design within the OpenROAD RTL-to-GDSII flow.
- Evaluate the impact of key physical design parameters on final Quality of Results (QoR).
- Compare candidate search algorithms for automated hyperparameter tuning.
- Identify optimal design parameters through multi-objective optimization of Power, Performance, and Area (PPA) using hyperparameter optimization.
- Determine the Pareto-optimal front within the explored design search space.

---

## Technical Background

### What is OpenROAD?

OpenROAD is an open-source toolchain that automates the complete RTL-to-GDSII flow: it ingests a Register Transfer Level (RTL) hardware description (typically Verilog) and produces a manufacturable GDSII layout.

Key characteristics of the toolchain:

- Provides a structured, repeatable flow orchestrated through Makefiles and Tcl scripts.
- Supports open-source process design kits such as **Sky130**, **ASAP7**, and **Nangate45**, as well as select commercial nodes.
- Ships with default configurations for common designs, including RISC-V CPU cores.
- Allows application-specific customization of the IC design process.
- Integrates machine-learning-based autotuning to achieve optimal PPA or any other target metric.

The flow is organized into six major stages — **Synthesis, Floorplan, Placement, Clock Tree Synthesis (CTS), Routing, and Finishing** — each composed of well-defined sub-steps:

<p align="center">
  <img src="images/openroad_rtl2gds_flow.png" alt="OpenROAD flow-scripts steps and sub-steps" width="850"/>
  <br/>
  <em>Figure 2 — OpenROAD flow-scripts: end-to-end stages from RTL input to GDSII generation.</em>
</p>

### Parameter Search Space

The OpenROAD flow exposes approximately **125 configurable parameters** spanning the platform- and design-specific configuration files. These parameters are grouped into the following categories:

| Category | Description |
|---|---|
| **Core Parameters** | Define core dimensions, aspect ratio, and utilization. |
| **Routing Parameters** | Specify metal layers to use, routing constraints, and congestion handling. |
| **Synthesis and Timing Parameters** | Control synthesis methodology (hierarchical vs. flat), clock period, buffer insertion, and slack margins. |
| **Macro Placement** | Manage macro halo, spacing, and channel width. |
| **Power Parameters** | Define power net voltages, IR-drop layers, and related settings. |

<p align="center">
  <img src="images/parameter_search_space.png" alt="Parameter search space categories" width="750"/>
  <br/>
  <em>Figure 3 — Categorization of the ~125 configurable OpenROAD flow parameters.</em>
</p>

### Optimal Parameter Search using AutoTuner

**AutoTuner** provides a top-level Python interface to the OpenROAD-Flow-Scripts (ORFS), implementing multiple interchangeable search algorithms. Its core features include:

- **"No-Human-In-Loop" parameter tuning** — fully automated exploration without manual intervention.
- **METRICS2.1 integration** — a standardized schema used to capture the PPA of each individual search trial.

The AutoTuner architecture accepts the design RTL, parameter configuration, libraries/macros, and parameter search ranges, and dispatches trials in parallel (via Ray/Tune) using one of two modes: an exhaustive **sweep** across all parameter combinations, or a **tune** mode driven by a selected search algorithm (HyperOpt, AxSearch, Optuna, NeverGrad, or Random search). Each candidate parameter set is passed through the full RTL-to-GDS flow, evaluated against the objective function (e.g., PPA), and the best-performing parameter set is retained.

<p align="center">
  <img src="images/autotuner_flow.png" alt="AutoTuner hyperparameter exploration flow" width="850"/>
  <br/>
  <em>Figure 4 — AutoTuner hyperparameter exploration pipeline.</em>
</p>

### Objective Function — Power, Performance, and Area (PPA)

IC design is inherently a **multi-objective optimization problem** across power, performance, and area. AutoTuner allows the user to define coefficient weights — (C<sub>power</sub>, C<sub>perform</sub>, C<sub>area</sub>) — that steer the direction of the search toward a specific optimization goal.

The optimization minimizes a composite score:

```
Score = (−ΣWᵢ · Metricᵢ_imp) · (1 + α · N_DRV)
```

where:

- `Power_imp  = (P_ref − P) / P_ref`
- `Perform_imp = (effCP_ref − effCP) / effCP_ref`
- `Area_imp   = (A_ref − A) / A_ref`
- `P` = total power, `effCP` = effective clock period, `A` = cell area
- `N_DRV` = number of design rule violations, `α` = penalty factor (default 0.1)

Representative coefficient settings used in this project:

| Objective | (C<sub>power</sub>, C<sub>perform</sub>, C<sub>area</sub>) |
|---|---|
| Performance-optimized | (100, 10000, 100) |
| Power-optimized | (10000, 100, 100) |
| Area-optimized | (100, 100, 10000) |

### What is X-HEEP?

**X-HEEP** (eXtendable Heterogeneous Energy-Efficient Platform) is a RISC-V microcontroller described in SystemVerilog, designed to be configurable for small and tiny embedded platforms while remaining extensible to support hardware accelerators.

The X-HEEP architecture comprises:

- **CPU Subsystem** — a RISC-V core (lowRISC Ibex) responsible for instruction execution and data processing.
- **Memory Subsystem** — 16 RAM banks (12 continuous, 4 interleaved) for efficient memory access.
- **Peripheral Subsystem** — SPI, I2C, GPIO, timers, power management, clock gating, and other open-source IP blocks integrated as needed.

<p align="center">
  <img src="images/xheep_block_diagram.png" alt="X-HEEP detailed block diagram" width="850"/>
  <br/>
  <em>Figure 5 — Detailed X-HEEP architecture, showing the CPU, memory, peripheral, AO peripheral, bus, and debug subsystems.</em>
</p>

<p align="center">
  <img src="images/xheep_simplified_arch.png" alt="X-HEEP simplified architecture" width="750"/>
  <br/>
  <em>Figure 6 — Simplified high-level view of the X-HEEP architecture.</em>
</p>

---

## Implementation and Evaluation

### OpenROAD-Flow-Scripts Implementation

Of the roughly 125 available parameters, a focused subset was manually configured for the initial optimal design, with the remaining parameters kept at their SKY130HD default values.

| Parameter | Description |
|---|---|
| `CLOCK_PERIOD` | Target clock period (ns) |
| `CORE_UTIL` | Controls standard cell density, ensuring sufficient whitespace for routing |
| `ASPECT_RATIO` | Reduces routing congestion and balances signal paths in both horizontal and vertical directions |
| `CORE_MARGIN` | Extra space around the core area for routing resources and signal buffering |
| `MACRO_PLACE_HALO` | Buffer space around macros to minimize interference |
| `MACRO_PLACE_CHANNEL` | Manages congestion and eases routing between macros |
| `PLACE_DENSITY_LB_ADDON` | Additional lower-bound increase to the target local/global placement density (%) |
| `FLATTEN` | Flattens the design hierarchy to improve runtime and manage memory usage |

*Table 1 — User-explored parameters for the OpenROAD-flow-scripts design.*

The resulting GDSII layout for X-HEEP, generated by the flow and opened in OpenROAD, is shown below:

<p align="center">
  <img src="images/xheep_gdsii_result.png" alt="Resulting X-HEEP GDSII opened in OpenROAD" width="650"/>
  <br/>
  <em>Figure 7 — Resulting X-HEEP GDSII layout (opened in OpenROAD).</em>
</p>

### Result Visualization in OpenROAD GUI

The OpenROAD graphical interface was used to inspect the hierarchical instance breakdown of the design — including module counts, macro counts, and per-block area — alongside the corresponding physical placement view.

<p align="center">
  <img src="images/openroad_layout_colored.png" alt="OpenROAD GUI hierarchy and placement view" width="500"/>
  <br/>
  <em>Figure 8 — X-HEEP placement view in the OpenROAD GUI, color-coded by hierarchical block.</em>
</p>

### AutoTuner Exploration

To identify optimal parameters systematically, a bounded search space was defined for AutoTuner exploration:

| Parameter | Range | Step Size |
|---|---|---|
| `CLOCK_PERIOD` | [100, 500] | 50 |
| `CORE_UTILIZATION` | [10, 50] | 10 |
| `CORE_ASPECT_RATIO` | [1, 1.5] | 0.1 |
| `PLACE_DENSITY` | [0.1, 0.5] | 0.1 |
| `FLATTEN` | [0, 1] | 1 |

*Table 2 — AutoTuner exploration range of parameters for the OpenROAD-flow-scripts design.*

This search space yields **9 × 5 × 6 × 5 × 2 = 2,700** possible parameter combinations under a full sweep. Using Hyperopt-based tuning, an optimal parameter set was located in just **10 trials** — a substantial reduction in search effort compared to exhaustive enumeration.

<p align="center">
  <img src="images/search_space_venn.png" alt="Search space reduction via Hyperopt tuning" width="480"/>
  <br/>
  <em>Figure 9 — Reduction of the effective search space: 2,700 possible combinations narrowed to 10 evaluated trials via Hyperopt-based tuning.</em>
</p>

### Parameter Tuning Results

The PPA score converged rapidly with increasing tuning iterations, and the AutoTuner-selected parameters showed clear differences from the initial, manually chosen user parameters:

| Parameter | User | Autotuner (Best Scored) |
|---|---|---|
| `CLOCK_PERIOD` | 500 | 300 |
| `CORE_UTILIZATION` | 20 | 40 |
| `CORE_ASPECT_RATIO` | 1 | 1.3 |
| `PLACE_DENSITY` | 0.1 | 0.2 |
| `FLATTEN` | 1 | 1 |

*Table 3 — Comparison of AutoTuner-predicted parameters vs. user-initialized parameters.*

The PPA score reduction over successive tuning iterations, together with a parallel-coordinates view of the explored parameter combinations, illustrates the convergence behavior of the search:

- PPA score vs. number of iterations shows a steep initial decline followed by convergence to a minimum after approximately 50 trials.
- The parallel coordinate view relates `CORE_ASPECT_RATIO`, `CORE_UTILIZATION`, and `CLOCK_PERIOD` to the resulting objective (`ray/tune/minimum`) score, highlighting which parameter combinations trend toward lower (better) scores.

### Pareto Analysis of Design Metrics

A three-dimensional Pareto analysis was performed across **Clock Period**, **Total Power**, and **Utilization** to identify the non-dominated set of design points — i.e., points for which no metric can be improved without degrading another.

<p align="center">
  <img src="images/pareto_3d_scatter.png" alt="3D Pareto front across clock period, total power, and utilization" width="750"/>
  <br/>
  <em>Figure 10 — 3D Pareto graph across Clock Period, Total Power, and Utilization, with the Pareto-optimal front highlighted in red.</em>
</p>

The Pareto front reveals several trade-off-efficient operating points — for example, configurations near a 300 ns clock period achieve the lowest utilization at moderate power, while configurations near 450 ns trade a longer clock period for reduced power at comparable utilization. This confirms that no single configuration dominates across all three objectives simultaneously, reinforcing the need for coefficient-weighted, multi-objective tuning rather than single-metric optimization.

---

## Conclusion

This project demonstrated a complete, automated RTL-to-GDSII physical design flow for the X-HEEP RISC-V microcontroller using the open-source OpenROAD toolchain and the SKY130HD process design kit. The overall methodology followed four stages:

1. Verilog RTL design as the flow input.
2. Initial, user-calculated parameters for configuration setup.
3. Configuration and optimization of Tcl and Python scripts to drive and refine the design.
4. Parameter tuning using an appropriate search algorithm, culminating in GDSII generation using the best-identified parameter set.

The results confirm that:

- A large (~125-parameter) physical design search space can be effectively narrowed using AutoTuner-driven hyperparameter optimization, reducing thousands of possible combinations to a small number of informative trials.
- Automated tuning (Hyperopt/TPE) identified parameter sets that outperformed manually chosen user defaults on the composite PPA objective.
- Multi-objective, Pareto-based analysis is essential in physical design, since power, performance, and area objectives are frequently in tension with one another.
- Fully open-source EDA flows are viable for realistic RISC-V SoC designs, supporting the broader goal of removing cost, expertise, and schedule barriers from hardware design.

<p align="center">
  <img src="images/autotuner_flow.png" alt="Overview of the design and tuning workflow" width="700"/>
  <br/>
  <em>Figure 11 — End-to-end workflow: RTL design → initial parameters → script optimization → parameter tuning → best-parameter GDSII.</em>
</p>

---

## References

- OpenROAD Project — [https://github.com/The-OpenROAD-Project](https://github.com/The-OpenROAD-Project)
- OpenROAD-Flow-Scripts — [https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts)
- X-HEEP (eXtendable Heterogeneous Energy-Efficient Platform) — open-source RISC-V microcontroller project
- A. Olofsson, keynote address, *International Symposium on Physical Design*, March 2018
- METRICS2.1 specification for EDA flow metric collection
- Bergstra, J. et al., *Tree Parzen Estimator (Hyperopt)*, 2013, Rowland Institute at Harvard
- Akiba, T. et al., *Optuna: TPE + CMA-ES*, 2019, Preferred Networks, Inc.

---

*This README was compiled from the project presentation "RTL to GDSII flow for RISC-V Application using OpenROAD" (Syed Waqar Ul Haq, FAU Technische Fakultät).*
