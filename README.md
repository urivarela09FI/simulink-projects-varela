# ⚡ Electrified Systems & Simulink Portfolio (`simulink-projects-varela`)

Index repository for **Jesús Uriel Varela Cruz** (`urivarela09FI`) — Mechatronics Engineering student (UNAM, expected graduation July 2027) and **MathWorks / Coursera Electrified Systems Design Engineer** certificate holder. It organizes system-level MATLAB/Simulink and Simscape models across power electronics, battery pack engineering, and electric powertrain control.

## 🧭 Quick Navigation (For Recruiters)

| Repository | Domain | Core Architecture & Highlights | Key Validated Metrics |
| :--- | :--- | :--- | :--- |
| [electric-vehicle-charger](https://github.com/urivarela09FI/electric-vehicle-charger) | Power Electronics / EVSE | 3-phase rectifier + DC-DC Buck converter (`ElectricVehicleCharger.prj`, auto-parameterized via `BuckConverterEquations.mlx`) | 208 V AC → 292.44 V DC link → **200 V DC** output (`D = 68.93%`, `L = 3.1 mH`, `C = 625 nF`) |
| [go-kart-motor-testing](https://github.com/urivarela09FI/go-kart-motor-testing) | Electric Driveline & FOC | PMSM powertrain selection & torque-controlled FOC (`SMXQ6_600_GoKart_Project.prj`, 2:3 chain drive) | **0–45 km/h in 5.02 s** (33.1 m, 0 wheel slip) with `SMXQ6-600` at 320 V DC |
| [battery-pack-design-testing](https://github.com/urivarela09FI/battery-pack-design-testing) | Battery & Thermal Modeling | 4P5S Panasonic UR18650ZTA module (`BatteryPackProject.prj`, Battery Builder, lumped thermal mass, CC-CV charger) | **18.5 V**, **10.6 Ah** eff. (11.6 Ah nom.), **0.98 kg**; 200 W discharge ~58 min; tuned **15.8 A** CC-CV (~45 min to 95% SOC) |

---

## 📦 Projects Overview

### 1. Electric Vehicle Charger — Power Stage Simulation
* **Repository:** https://github.com/urivarela09FI/electric-vehicle-charger
* **Scope:** Full-wave three-phase AC diode rectifier feeding a switched DC-DC Buck converter in Continuous Conduction Mode (CCM), with automated startup calculations and DCM sanity checks via `BuckConverterEquations.mlx`.
* **Key Specs:** 208 V L-L RMS (60 Hz) input, ~10 mF DC-link capacitor (0.19 V ripple), 20 kHz switching, 20 Ω load, ≤ 1 A inductor ripple, ≤ 10 V output ripple.

### 2. Electric Go-Kart — PMSM Motor Testing & FOC Tuning
* **Repository:** https://github.com/urivarela09FI/go-kart-motor-testing
* **Scope:** Comparative evaluation of candidate PMSM motors (`Swiss_Mekatronix SMXQ6-600` vs. `ABB_BALDOR HDS180-4876B`) under identical FOC torque control, longitudinal tire/slip dynamics, and model-workspace parameter persistence.
* **Key Specs:** 50 kg chassis + 30 kg driver (plus motor mass), 2:3 chain ratio, 1e-4 s sample time; `SMXQ6-600` selected (5.02 s vs. 5.22 s).

### 3. Battery Pack Design & Testing — Simscape Battery
* **Repository:** https://github.com/urivarela09FI/battery-pack-design-testing
* **Scope:** End-to-end module sizing, constant-power discharge/thermal screening (305 K ambient, < 330 K limit), series scaling (3 modules for 750 W), and CC-CV charging optimization (295 K ambient, < 325 K limit).
* **Key Specs:** 4P5S module (214.6 Wh, 0.00047076 m³), exported `Module_UR1865_lib.slx` library and `+Batteries` Simscape package; 100% score across all three project assessments.

---

## 🛠️ Core Stack & Tooling

* **Environment:** MATLAB / Simulink (R2026b), Simulink Projects (`.prj`), Model Workspace persistence, Git / GitHub.
* **Simscape & Control Ecosystem:** Simscape, Simscape Battery, Simscape Electrical, Simscape Driveline, Motor Control Blockset (project-specific).

## 🚀 How to Explore & Run

1. Pick a repository from the table above based on your focus area (power conversion, traction/FOC, or battery/thermal systems).
2. Clone the target repository and open its `.prj` file in MATLAB to initialize paths and startup/workspace parameters.
3. Open the main `.slx` model, click **Run**, and inspect the logged `Scope` / `Record` signals.

## 📫 Contact & Background

* **Gmail:** jesusurielvarelacruz@gmail.com
* **GitHub:** [@urivarela09FI](https://github.com/urivarela09FI)
* **Focus Areas:** Electrified powertrains, HV/LV battery systems, power electronics, HIL/MIL simulation, and smart manufacturing.
