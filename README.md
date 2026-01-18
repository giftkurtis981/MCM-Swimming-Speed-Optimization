# MCM-ICM [2026]-Problem-[B]: Swimming Speed Optimization & Energy Supply Analysis
This repository contains the complete MATLAB code for the swimming speed optimization model, which predicts optimal speed distribution and energy supply ratios (phosphagen, glycolytic, aerobic) for 50m, 100m, and 200m freestyle events. The model integrates gradient descent parameter tuning, physiological constraints (energy metabolism + lactate dynamics), and multi-index sensitivity analysis to ensure accuracy and robustness.

## 1. Environment Requirements
- Software: MATLAB R2022b or later (required toolbox: Optimization Toolbox for `fmincon`)
- Hardware: No special requirements (total runtime ≤ 5 minutes for all distances)

## 2. File List & Core Functions
| Filename                  | Core Functions                                                                 |
|---------------------------|--------------------------------------------------------------------------------|
| `main_optimization.m`     | Program entry: Parameter initialization → gradient descent tuning → distance-specific optimization → sensitivity analysis → result comparison & saving |
| `gradient_descent.m`      | Gradient descent parameter tuning (minimizes prediction deviation) + auxiliary functions (`calculate_parameter_deviation`, `setup_distance_params`) |
| `swimming_optimize.m`     | Speed optimization (`optimize_speed_distribution`) + physiological simulation (`swimming_simulation_physio`) + constraint definition (`swimming_constraints_physio`) |
| `sensitivity_analysis.m`  | Multi-index sensitivity analysis (`perform_sensitivity_analysis`) + metric calculation (`calculate_metric`) + heatmap visualization |
| `visualization.m`         | Result visualization: Single-distance plots (speed, power, energy, lactate) → multi-distance comparison charts → convergence curve & parameter tuning plots |
| `utils.m`                 | Helper functions: Result storage (`store_results`) + parameter comparison saving (`save_parameter_comparison`) |

## 3. Quick Run Guide
1. Download all `.m` files from this repository and place them in the same MATLAB working directory.
2. Open `main_optimization.m` — no parameter modifications are needed (default settings include optimized initial parameters for 50m/100m/200m).
3. Click the "Run" button in MATLAB. The program will automatically execute:
   - Gradient descent parameter tuning (outputs iteration progress and deviation improvement rate)
   - Optimal speed distribution calculation for 3 distances
   - Physiological simulation (energy consumption + lactate dynamics verification)
   - Multi-parameter sensitivity analysis
   - Comprehensive result comparison (optimized time vs. world records)
   - Automatic generation of visualization plots (saved as PNG files in the working directory)

## 4. Core Model Details
### 4.1 Optimization Objective
Minimize total swimming time (swimming time + turn time) under physiological constraints:
- Energy limits: Phosphagen (Eₚₘₐₓ) + Glycolytic (E₉ₘₐₓ) energy capacity
- Lactate threshold: Final lactate concentration ≤ 20 mmol/L
- Speed bounds: Stage-specific minimum/maximum speed (e.g., 50m sprint: 2.0–3.0 m/s)

### 4.2 Energy Supply Mechanism
| Distance | Number of Stages | Dominant Energy System | Key Features |
|----------|------------------|------------------------|--------------|
| 50m      | 4                | Phosphagen             | Short burst, high initial speed, minimal aerobic contribution |
| 100m     | 5                | Mixed (Phosphagen + Glycolytic) | Balanced speed maintenance, single turn underwater phase |
| 200m     | 9                | Aerobic-enhanced       | Multiple turns, sustained speed, higher aerobic energy ratio |

### 4.3 Key Parameters
- Kinematic: Drag coefficient (`k`), stage lengths (`L`), turn time (`t_turn`)
- Physiological: Maximum energy/power for three systems (`Eₚₘₐₓ`, `Pₐₘₐₓ`), lactate dynamics coefficients (`alpha`, `beta`, `gamma`), critical power (`critical_power`)

## 5. Result Outputs
- Optimized parameters: Saved as `optimized_parameters.mat` (initial vs. tuned parameters)
- Comprehensive results: Saved as `all_optimization_results.mat` (speed distribution, energy ratios, lactate data)
- Visualization plots: Convergence curve, parameter comparison bar chart, sensitivity heatmap, multi-distance comparison plots
