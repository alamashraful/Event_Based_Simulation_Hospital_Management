# Event-Based Simulation Models using Simulus

This repository contains the development of **Discrete-Event Simulation (DES) models** implemented using the **Simulus** event-driven simulation framework.

The project documents the complete modeling journey:

1. Conceptual model (pen-and-paper design)
2. Basic event-based simulation implementation
3. Extended multi-run experiments
4. Configuration comparison
5. Statistical analysis and performance evaluation

The goal is not only to build a working simulation, but to demonstrate how a simulation model evolves from a conceptual abstraction into a decision-support tool.

---

## 1. Conceptual Modeling (Pen-and-Paper Phase)

Before writing any code, the system was designed using a conceptual modeling approach.

### Steps Taken

* Identified **entities** (e.g., patients, jobs, requests)
* Defined **resources** (e.g., rooms, servers)
* Specified **events**:

  * Arrival
  * Service start
  * Service completion
  * Resource release
* Mapped **state variables**

  * Queue length
  * Resource status
  * Blocking conditions

The model was initially drawn as:

* Event-flow diagrams
* State transition descriptions
* Timeline sketches

This phase ensured that:

* System logic was validated before implementation
* Assumptions were explicitly documented
* Dependencies and bottlenecks were identified early

---

## 2. Basic Event-Based Simulation (Single Run)

The first implementation focused on:

* Pure event scheduling using Simulus
* Explicit event handlers
* Manual control of event calendar

### Features

* Single configuration
* Single simulation run
* Basic performance metrics:

  * Waiting time
  * Utilization
  * Throughput
  * Queue length

This stage validated:

* Logical correctness of event flow
* State transitions
* Proper scheduling and cancellation of events

The objective here was correctness, not optimization.

---

## 3. Multiple Runs and Stochastic Stability

After validating the base model, the simulation was extended to support:

* Multiple independent replications
* Controlled random seed management
* Warm-up period handling
* Statistical averaging

### Why Multiple Runs?

Because discrete-event simulations are stochastic, one run is not sufficient for reliable inference.

We introduced:

* Replication loops
* Aggregation of performance metrics
* Mean and variance estimation
* Confidence interval estimation (optional depending on implementation)

This transformed the model from a demonstrator into an experimental tool.

---

## 4. Configuration Experiments

Next, the model evolved to allow systematic exploration of system configurations.

Examples:

* Varying number of resources
* Changing arrival rates
* Modifying service time distributions
* Introducing priority rules or blocking logic

Each configuration was evaluated across multiple replications.

This phase enabled:

* Comparative analysis
* Bottleneck identification
* Sensitivity analysis
* Trade-off evaluation

---

## 5. Advanced Extensions (“Twists”)

To reflect real-world complexity, additional dynamics were introduced:

* Blocking and resource contention
* Conditional event triggering
* Serial dependency effects
* System congestion behavior
* Performance degradation under load

This stage emphasized:

* Behavior under high utilization
* Emergent dynamics
* Non-linear performance effects

---

## 6. Statistical and Analytical Layer

Beyond running simulations, this repository includes:

* Aggregated experiment outputs
* Comparative metric tables
* Optional regression or correlation analysis
* Interpretation of stochastic variability

The focus is on:

* Evidence-based comparison
* Understanding system sensitivity
* Supporting structured decision-making

---

## 7. Why Event-Based Simulation (Simulus)?

This project intentionally uses **event-based modeling** rather than process-based simulation.

Advantages observed:

* Full control over event scheduling
* Explicit representation of state transitions
* Transparent modeling of causal chains
* Easier debugging of complex event interactions
* Greater flexibility for experimental extensions

Event-based simulation is particularly suitable for:

* Systems with complex dependencies
* High resource contention
* Research-oriented simulation experiments

---

## 8. How to Run

### Requirements

* Python 3.x
* Simulus library
* NumPy (optional)
* Pandas (optional)
* Matplotlib (optional)

### Example

```bash
python basic_simulation.py
```

For experiments:

```bash
python config_analysis.py
```

---

## 9. Learning Progression Summary

This repository demonstrates a structured simulation workflow:

1. Conceptual abstraction
2. Event-based implementation
3. Model verification
4. Replication and statistical stabilization
5. Configuration experimentation
6. Analytical interpretation

It reflects how simulation evolves from a simple coded model into a rigorous experimental framework.

---

## 10. Future Improvements

Possible next steps:

* Automated experiment batching
* Formal confidence interval reporting
* Visualization dashboard
* Integration with statistical testing frameworks
* Hybrid agent-based extension

