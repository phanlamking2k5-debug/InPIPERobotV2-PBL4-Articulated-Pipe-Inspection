
# InPIPERobotV2 - Articulated In-Pipe Inspection Robot (PBL4)

An open-source 3-segment articulated in-pipe inspection robot engineered to navigate and monitor 80 mm inner-diameter (ID) pipe networks. Built as an academic Project-Based Learning (PBL4) engineering design at Da Nang University of Technology (DUT).

---

## 📌 Features & Key System Components

* **3-Segment Articulated Kinematics:** Flexible multi-segment mechanical chassis designed for smooth traversal inside narrow 80 mm ID pipes and curves.
* **Core Controller:** Powered by an **ESP32-C3 SuperMini** microcontroller for lightweight processing and real-time control.
* **Motor Control & Actuation:** Dual **DRV8833** dual H-bridge motor drivers paired with High-Torque **N20** micro geared motors.
* **Orientation & Kinematics Sensing:** Integrated **MPU6050** 6-axis IMU (gyroscope + accelerometer) for pitch/roll/yaw telemetry and stability tracking.
* **Visual Inspection System:** High-definition **USB Endoscopic Camera** for live video feed capture inside pipelines.
* **Telemetry & Encoder Simulation:** Custom simulated wheel encoders for distance estimation and odometry tracking.
* **Custom Printed Circuit Board:** Dedicated PCB designed in EasyEDA for compact wiring and low signal noise.

---

## 📁 Repository Structure

```text
InPIPERobotV2/
├── CAD/              # Autodesk Fusion 360 source files, 3D printing STL models, mechanical drawings
├── Hardware/         # EasyEDA PCB schematics, component layouts, and Gerber files
├── Firmware/         # ESP32-C3 source code (PlatformIO / C++ / Arduino framework)
├── Software/         # Desktop host application for real-time video stream & sensor telemetry
└── Docs/             # Technical project report (PDF), presentation slides, and block diagrams
