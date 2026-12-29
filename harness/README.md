# AutoTune-FX: GPU Optimization & Fan Aerodynamics

## Significance of the Project
**AutoTune-FX** is a hardware-aware GPU optimization and empirical benchmarking framework for 3D Lattice Boltzmann Method (LBM) Computational Fluid Dynamics (CFD) built on **FluidX3D** and **OpenCL**. It eliminates manual GPU tuning by:
- Profiling OpenCL kernels at nanosecond resolution to isolate memory-bandwidth bottlenecks.
- Automatically sweeping work-group sizes ($W_G \in [32, 512]$) to maximize GPU occupancy.
- Advising on VRAM footprints for FP32 vs. FP16S/FP16C precision formats (saving ~40.9% VRAM).
- Dynamically verifying numerical accuracy (MAE, Mean Relative Error %) and scaling efficiency using **Amdahl's Law**.

---

## Fan Modules

### 3D Aerodynamic Flow & Fan Models
![Fan Aerodynamic Wakefield](../figures/simulation_fan_wakefield.jpg)

All 3D turbomachinery CAD models are located in `harness/aero_models/`:
1. **Swept Axial Fan (`fan_a_swept_axial.stl`)** — Multi-blade swept axial propeller for high-volume axial airflow and wake vortex analysis.
2. **Toroidal Fan (`fan_b_toroidal.stl`)** — Closed-tip toroidal blade geometry designed for low-noise aerodynamic efficiency.
3. **Centrifugal Radial Blower (`fan_c_centrifugal.stl`)** — Backward-curved radial impeller for high static-pressure displacement.

---

## How to Run

### 1. Start the Backend (FastAPI + OpenCL Engine)
```powershell
cd harness/backend
python -m uvicorn main:app --host 0.0.0.0 --port 8000
```

### 2. Start the Frontend (React + Vite Dashboard)
```powershell
cd harness/frontend
npm install
npm run dev
```

### 3. Open the Dashboard
Navigate to **`http://localhost:3000/`** in your browser.
