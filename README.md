# Adaptive Point-Tracking Control of Cooperative Multi-Robots Box Pushing

This project implements an **Adaptive Point-Tracking Control (APTC)** algorithm for cooperative multi-robot box pushing.  
The goal is to enable two differential-drive robots to push a box in a **straight-line trajectory** while maintaining orientation and contact balance.

## 🚀 Overview
Conventional **Point-Tracking Control (PTC)** enables straight motion tracking but cannot correct for box orientation drift during cooperative tasks.  
The proposed **APTC** enhances PTC by integrating **bumper feedback** through a proportional controller that adaptively adjusts the PTC gain based on contact imbalance.

## ⚙️ System Setup
- **Robots:** 3 × Pololu 3pi+  
  - 2 pushers  
  - 1 observer (measures box yaw via gyroscope)  
- **Control Architecture:**
  - PID speed controller for each wheel  
  - PTC for trajectory tracking  
  - APTC for adaptive gain tuning based on bumper feedback  
- **Test Path:** 1 m straight track on a uniform surface  

## 🧪 Experiments
Two hypotheses were tested:

1. **H1:** PTC alone can maintain straight box translation  
2. **H2:** APTC provides robustness against initial box orientation errors  

Performance metrics included:
- Translation and yaw RMSE  
- Final position error and precision  
- Robustness to start delays (0–500 ms)

## 📊 Results
- **PTC:** Maintained straight motion but failed to stabilize box orientation  
- **PID:** Reduced yaw errors but unstable mid-path  
- **APTC:** Achieved **lowest yaw deviation (≈2.3° RMSE)** and consistent trajectory under delays  
- **Conclusion:** APTC outperformed both PID and PTC in precision and robustness  

## 🧭 Key Features
- Adaptive gain tuning using bumper feedback  
- Cooperative multi-robot control without external sensors  
- Robust against delays and initial orientation errors  

## 🔬 Future Work
- Extend APTC for non-linear trajectories  
- Improve adaptive gain scheduling for faster response  
- Explore real-time multi-agent communication integration  

## 📂 Repository
Code and experiment data available at:  
👉 [https://github.com/nongmelt/box_pushing](https://github.com/nongmelt/box_pushing)


