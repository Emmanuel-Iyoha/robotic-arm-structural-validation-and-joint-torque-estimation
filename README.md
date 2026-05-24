# <span style="color:#2ecc71;">Structural Integrity & Actuator Torque Validation of a 3D-Printed Robotic Arm</span>
This repository documents the static structural analysis of a lightweight robotic arm. The project ensures the physical structure can safely handle a targeted payload at maximum horizontal extension before transitioning into dynamic software simulation.

---
## <span style="color:#2ecc71;">📌 Project Milestones Achieved Arm</span>
* **Structural FEA:** Validated structural safety margins using **ANSYS Static Structural**.
* **Analytical Verification:** Cross-referenced FEA data with first-principle physics (Principle of Moments) to determine minimum joint torques.

---
## <span style="color:#2ecc71;"> 📐 1. Mechanical Design & Worst-Case Configuration</span>
The arm was evaluated in its absolute **worst-case structural scenario**: fully extended horizontally as a cantilever beam. This orientation maximizes the bending moments at the base joints.

* **Target Payload:** 5N (approx. 0.51 kg) acting at the tip of the gripper.

![Fusion 360 Render](images/robotic_arm_complete.png)
*Figure 1: CAD Assembly visualization and actuator allocation.*

---
## <span style="color:#2ecc71;">💻 2. Finite Element Analysis (ANSYS Static Structural)</span>
Using **ANSYS Static Structural**, the assembly was meshed and subjected to gravity and the 5N payload.
### <span style="color:#2ecc71;">Key Results:</span>
* **Maximum von-Mises Stress:** 5.86 MPa. As expected, the stress concentrations (cyan/light blue regions) are localized near the shoulder joint and the first forearm link connection where bending moments peak.
* **Minimum Factor of Safety (FOS):** 6.82. This high safety margin guarantees structural survival under static loads and leaves excellent overhead for dynamic acceleration spikes.

| Metric | Value |
| :--- | :--- |
| **Applied Payload Force** | 5.0 N |
| **Max Equivalent Stress** | 5.8588 MPa |
| **Minimum Safety Factor** | 6.8273 |

![von-Mises Stress Plot](images/equivalent_von-mises_stress_plot.png)
*Figure 2: Equivalent (von-Mises) Stress Distribution.*

![Factor of Safety Plot](images/safety_factor_plot.png)
*Figure 3: Structural Factor of Safety Map.*

---
## <span style="color:#2ecc71;">📝 3. Analytical Torque Calculations (Principle of Moments)</span>
To verify actuator requirements, static joint torques were calculated manually. The math accounts for the discrete weights of the 3D-printed links, the embedded motors, and the payload acting at their respective centers of gravity (CG):

$$\tau_i = (F_{\text{payload}} \cdot L_{\text{payload\_i}}) + \sum (m_{\text{link\_j}} \cdot g \cdot L_{\text{link\_j\_i}})$$

The complete mathematical breakdown, including step-by-step moment calculations for the shoulder, elbow, and wrist joints, can be found in the attached PDF:
👉 **[View the Analytical Calculations PDF](./torque_estimation_analysis.pdf)** *(Replace with your actual PDF filename)*

---
## <span style="color:#2ecc71;">🚀 Future Outlook: Dynamic Simulation (ROS 2 & Gazebo)</span>
With the physical structure and static torques validated, the next phase of this project will move into the software domain:
1. **URDF Generation:** Exporting the CAD geometry into a Unified Robot Description Format, embedding the precise mass and inertia tensors ($I_{xx}, I_{yy}, I_{zz}$) derived from Fusion 360.
2. **Physics Simulation:** Importing the model into **ROS 2** and **Gazebo** using `ros2_control`.
3. **Dynamic Torque Tracking:** Streaming live effort feedback (`/joint_states/effort`) to study how transient forces and dynamic accelerations impact our structural safety margins in real-time.

