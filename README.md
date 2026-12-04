# Learning an Interpretable Router from Structured Pre-Routing Signals

## Project Description

Agentic forecasting systems can improve predictive performance by allocating additional inference compute to retrieval, reasoning, and delegation. However, the benefits of additional compute vary across questions. While some questions benefit from more extensive agentic workflows, others incur unnecessary costs or even experience a decline in forecast quality. This project investigates whether structured information available after an initial inexpensive direct forecast but before the routing decision can predict the marginal value of additional agentic compute and improve the tradeoff between forecasting quality and computational cost on unseen data.

Using 1,099 matched pairs of models and questions spanning five base model families and 228 unique forecasting questions, we develop interpretable routing policies that dynamically decide whether to retain the direct forecast or escalate to a more computationally expensive Orchestrator workflow. We evaluate these policies on a separate chronological test set against four transparent baselines, including always stopping, always routing, random routing, and routing based on forecast uncertainty. We examine routing policies under both computational cost penalties and budget constraints to assess whether adaptive compute allocation can achieve a more favorable balance between forecasting quality and computational cost.

## Environment Setup

**Python 3.10+** is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/MarioMatsas/ML4Science.git
   ```
2. Create and activate a virtual environment:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Running the Project

1. Activate the virtual environment:

   ```bash
   source .venv/bin/activate
   ```
2. Launch Jupyter and open the main notebook:

   ```bash
   jupyter notebook project.ipynb
   ```

## Collaboration

This project was conducted in collaboration with the **Science, Technology, and Innovation Policy (STIP) Lab** at EPFL, supervised by **Atin Aboutorabi**, as part of the CS-433 Machine Learning **ML4Science** initiative.

## Authors

- Mario Matsas (mario.matsas@epfl.ch)
- Ioanna Poulou (ioanna.poulou@epfl.ch)
- Abdullah Rehman (TODO: Add email)
