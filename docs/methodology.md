# Phase 2 — Experimental Methodology

## Objective
Evaluate whether collision-aware diffusion guidance changes
trajectory prediction accuracy and behavior.

## Experimental design
- Dataset: nuPlan Mini
- Evaluation: 50 scenarios from two held-out driving logs
- Original model: Diffusion Planner (Zheng et al., ICLR 2025)
- Checkpoint: Phase 1, Epoch 100, EMA weights
- Baseline: Unguided diffusion inference
- Treatment: Collision-guided diffusion inference
- Same model weights for both conditions
- Matched random seeds (42 + scenario index)
- Prediction horizon: 80 steps, approximately 8 seconds

## Metrics
- Average Displacement Error (ADE)
- Final Displacement Error (FDE)
- Average trajectory displacement between predictions
- Inference runtime

## Limitations
This experiment is open-loop.
ADE/FDE do not establish collision avoidance or operational safety.
Closed-loop collision and TTC evaluation remain future work.
Timing is preliminary and not a real-time deployment benchmark.
