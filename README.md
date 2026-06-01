# UH-1H Pilot-in-the-Loop GNC Simulation

Manual flight simulation of the Bell UH-1H Iroquois helicopter implemented
in MATLAB/Simulink. A PlayStation gamepad maps to the four helicopter control
axes — collective, longitudinal cyclic, lateral cyclic, and tail rotor — via
a cascaded PID controller with partial feedback linearisation.

---
 
## Demo
 
[![UH-1H Helicopter Simulation Demo](https://img.youtube.com/vi/TKlEE1iyQsU/0.jpg)](https://www.youtube.com/shorts/TKlEE1iyQsU)
 
---

## Requirements

| Tool | Version |
|------|---------|
| MATLAB | R2024b |
| Simulink | R2024b |
| Aerospace Blockset | R2024b |
| PlayStation gamepad | USB connected |

---

## Quick Start

**1. Clone the repository**
```bash
git clone https://github.com/ashvath100/helicopter-gnc-simulink.git
cd helicopter-gnc-simulink
```

**2. Open MATLAB and navigate to the folder**
```matlab
cd('path/to/helicopter-gnc-simulink')
```

**3. Initialise workspace**
```matlab
visual3D = true;
```

**4. Open the model**
```matlab
open_system('UH1_joystick.slx')
```

**5. Connect PlayStation gamepad via USB, then press Run in Simulink**

---

## Gamepad Controls

| Axis | Physical input | Channel | Saturation |
|------|---------------|---------|------------|
| Axis 1 — Left stick X | Yaw | Yaw rate | ±0.5 rad/s |
| Axis 2 — Left stick Y | Lateral | Lateral velocity | ±10 m/s |
| Axis 3 — L2/R2 triggers | Collective | Climb rate | ±5 m/s |
| Axis 5 — Right stick Y | Forward | Forward velocity | ±65 m/s |

Centre all sticks → helicopter hovers automatically.
R2 trigger → climb. L2 trigger → descend.

---

## Control Architecture

Four independent channels:
- **Altitude** — single PID on climb rate → collective pitch θ₀
- **Forward** — cascaded PID on forward velocity → pitch → longitudinal cyclic θs
- **Lateral** — cascaded PID on lateral velocity → roll → lateral cyclic θc
- **Yaw** — single PID on yaw rate → tail rotor collective θT

---



## References

- P. D. Talbot and L. D. Corliss, *A Mathematical Force and Moment Model of a
  UH-1H Helicopter for Flight Dynamics Simulations*, NASA TM-73254, 1977.
- MathWorks, *Helicopter Modeling and Simulation*, Aerospace Blockset R2024b.
