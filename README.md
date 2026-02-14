# 🜂 Contract-Net over Lévy Flights

### Distributed Task Allocation in a MANET using NS-3

> *Nodes wander. Tasks emerge. Proximity becomes opportunity.
> From stochastic motion, coordination arises.*

---

## Overview

This project simulates a **Mobile Ad Hoc Network (MANET)** in **NS-3** where nodes collaboratively execute distributed tasks according to their hardware capabilities.

The system implements a simplified **Contract Net Protocol** within a two-level hierarchical network, while nodes move according to stochastic mobility models — including **Lévy flights**.

The central question:

> Is it possible to simulate a contract-net-based distributed computing system in NS-3 under realistic mobility dynamics?
> What changes when node movement follows Lévy flight patterns?

---

## System Architecture

Two hierarchical node types were defined by extending NS-3 node classes:

### Level 1 Nodes

* Threads (CPU capacity)
* RAM

### Level 2 Nodes

* Threads
* RAM
* Task queue

Each task contains:

* Required threads
* Required RAM
* Duration (modeled as number of UDP packet exchanges)

---

## Mobility Model

Two mobility mechanisms were evaluated:

### 1. Brownian Motion

Standard Gaussian displacement.

### 2. Lévy Flights

Displacements sampled from a **Pareto distribution**:

$$
\alpha = 3.0, \quad x_m = 3.0
$$

This produces mostly short movements with occasional long jumps, emulating human-like mobility patterns.

---

## Contract Net Implementation

The protocol consists of two phases:

### 1. Announcement & Bidding

A Level 2 node:

* Pops a task from its queue
* Detects neighbors within radius 50
* Forms a star topology
* Broadcasts a UDP task announcement

### 2. Selection (2D Knapsack Optimization)

Nodes compete to execute the task.

Selection is modeled as a **two-dimensional knapsack problem**:

* Capacity dimensions: threads, RAM
* Utility function: norm of hardware vector

The selected nodes maximize total utility under task constraints.

---

## Execution Phase

Once selected:

* A **complete graph** is formed among participating nodes
* Each pair exchanges *t* UDP packets
* Packet count represents task duration

---

## Experiments

### Experiment 1

* Level 1: 10 nodes
* Level 2: 4 nodes
* Mobility: Brownian
* Higher hardware capacity in Level 2: Yes
* Packet capture: Enabled

Result: Participation concentrated in nodes 2 and 10.

---

### Experiment 2

* Level 1: 10 nodes
* Level 2: 4 nodes
* Mobility: Lévy Flights
* Higher hardware capacity in Level 2: Yes
* Packet capture: Disabled

Result: Node 12 (Level 2) dominated participation; node 9 did not participate.

---

### Experiment 3

* Level 1: 20 nodes
* Level 2: 4 nodes
* Mobility: Lévy Flights
* Higher hardware capacity in Level 2: No
* Packet capture: Disabled

Explored scaling behavior and capacity symmetry effects.

I ran all the simulations in [ns-3-dev-adhoc](https://github.com/este6an13/ns-3-dev-adhoc) repo, which is just the existing ns-3 library but extended to support my implementation.

---

## Stochastic Components

Random variables used:

| Variable               | Distribution     |
| ---------------------- | ---------------- |
| Displacement           | Pareto           |
| Velocity               | Uniform          |
| Direction              | Uniform          |
| Threads                | Discrete Uniform |
| RAM                    | Discrete Uniform |
| Task duration          | Discrete Uniform |
| Inter-packet time      | Exponential      |
| Inter-publication time | Exponential      |

---

## Observations

* Lévy mobility increases variability in participation.
* Hardware asymmetry concentrates execution in higher-capacity nodes.
* Increasing node count introduces:

  * IP collision risk
  * Simulation instability
  * Scalability limits with PCAP capture

---

## Limitations

* No automated meta-simulation for parameter sweeps.
* Logging not persisted to structured files.
* Results based on single runs rather than averaged ensembles.
* IP collision constraints limit network scaling.

---

## Tools

* NS-3
* UDP-based communication
* Custom mobility model (Pareto displacement)
* Custom task allocation logic

---

## Conceptual Frame

This simulation can be interpreted as:

* A distributed computing system without central authority
* A stochastic coordination process
* A mobility-aware contract negotiation mechanism
* A minimal model of opportunistic distributed collaboration
