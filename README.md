# 🚁 Minidrone Competition Challenge
### Autonomous quadcopter navigation · MATLAB/Simulink · Model-Based Design · OpenText

---

## 📖 Overview

This repository contains the development of an **autonomous line-following algorithm** for the **Parrot Mambo Minidrone**, built using **MathWorks Model-Based Design** methodology and managed through **OpenText** for lifecycle traceability.

The project spans the full engineering lifecycle — from system requirements definition and model-based algorithm development to simulation validation and real-hardware deployment — all within the MATLAB & Simulink ecosystem.

---

## 🎯 Mission Requirements

| # | Requirement | Metric |
|---|-------------|--------|
| 1 | **Vertical takeoff** and hover for 5 s at 1 m above the starting point | Hovering accuracy |
| 2 | **Follow a red line** with max deviation ≤ half the line width | Line-following accuracy |
| 3 | **Land on the circular red spot** at the end of the track within 50% of fuselage length tolerance | Landing accuracy |
| 4 | **Maintain flight height** within [0.7, 1.5] m from the ground | Height envelope |
| 5 | **Perform a 360° yaw rotation** before landing | Yaw check |
| 6 | **Complete the full mission** (takeoff → landing) within 3 minutes on a max 5 m track | Mission time |
