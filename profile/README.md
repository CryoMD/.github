# 🧬 CryoMD

### High-performance C++/Qt Framework for Cryo-EM/ET Conformational Variability Studies

Welcome to the CryoMD organization. CryoMD provides a standalone ecosystem for running, inspecting, and analyzing cryo-EM/ET data, specifically designed to replace legacy MDSPACE and MDTOMO Python-based workflows with a lighter, faster, and more ergonomic C++ implementation.

---

## 🚀 Project Overview

CryoMD is a high-performance computational framework for analyzing conformational variability in cryo-EM studies. Built on a native C++ core, it provides a streamlined pipeline for applying the CryoMD method to cryo-EM/ET data and is optimized for deployment on both local workstations and High-Performance Computing (HPC) clusters.

### Core Capabilities

- End-to-End Workflow in an intuitive GUI interface.
- Multi-Format Support: Native import for XMIPP RELION and CryoSPARC.
- Advanced Modeling: Support for Martini, GO, and CHARMM force fields.
- Integrated Analysis: Built-in PCA space exploration and molecular visualization to reduce reliance on external tools.
- HPC Optimized: A dedicated static CLI for Slurm-based systems with minimal runtime requirements.

---

## 🏗 Software Architecture

CryoMD is structured into three distinct layers to ensure flexibility and reusability:

| Layer           | Technology              | Purpose                                                          |
| --------------- | ----------------------- | ---------------------------------------------------------------- |
| Core Library    | C++ (Header-only / API) | Reusable components for data prep, reconstruction, and MD setup. |
| GUI Application | Qt & VTK                | Interactive workflow management and visual inspection.           |
| HPC CLI         | Static C++              | Computationally heavy execution on clusters (OpenMPI/OpenMP).    |

---

## 🛠 Repository Map

Our development is split across several repositories to separate core logic from packaging and external forks.

<img width="4799" height="2329" alt="647809961-83139b8a-372c-4a87-8df2-4861a318404d" src="https://github.com/user-attachments/assets/5ee8bc56-6253-4983-8d11-e4758aff1377" />

### 📦 Public Repositories

- cryomd-genesis: Our maintained fork of GENESIS, featuring CryoMD-specific fixes and build adaptations.
- cryomd-external-rpms: Automation pipeline for building RPM packages targeting EL9 and EL10.
- cryomd-external-debs: Automation pipeline for building DEB packages targeting Debian-based systems.
- cryomd-external-appimage: Automation for portable AppImage releases of external dependencies.

### 🔒 Private Repositories

- CryoMD: The heart of the project. Contains the C++ library, Qt/VTK GUI, tests, and documentation.
- cryomd-rtb2: Maintained fork of RTB2 for normal mode analysis with manual block-size selection support.

---

## 💻 Technical Stack

### Internal Dependencies

The CryoMD core links against the following high-performance libraries:

- Linear Algebra: Eigen
- Visualization: VTK & JKQTPlotter
- Interface: Qt
- Data I/O: HighFive
- Analysis: UMAPPP (Optional dimensionality reduction)

### External Toolchain

CryoMD orchestrates several scientific tools via system calls:

- MD Engine: GENESIS
- NMA Tools: RTB2, ElNémo
- Topology: Smog2, Martinize2
- Processing: XMIPP Toolset

---

## 📦 Deployment & Installation

We provide multiple distribution methods to ensure the software runs across various environments:

- Linux (Enterprise): RPM packages for EL9/EL10 (x86_64 & aarch64).
- Linux (Debian): DEB packages for Debian-based (x86_64 & aarch64).
- Linux (Generic): Portable AppImages for easy distribution (x86_64 & aarch64).
- All-in-One Bundles: Makeself archives containing the GUI and all external tools (x86_64 & aarch64).
- Windows/macOS: Currently supported via Linux Virtual Machines to ensure consistency across the XMIPP dependency stack.

---

## 🧪 Beta Testing & Early Access

CryoMD is currently in a semi-private testing phase. If you are interested in using CryoMD for your research, we provide:

- 🛠 Installation Support: Guided setup for your specific environment.
- 🎓 Training: Onboarding to get you up to speed with the workflow.
- 📊 Experimental Support: Help with processing your actual datasets.

Your feedback will directly influence the evolution of the GUI and the stability of the core library.

To request access, please contact:

- slavica [dot] jonic [at] sorbonne-universite [dot] fr
- benjamin [dot] gallois [at] sorbonne-universite [dot] fr

[1] [Vuillemot, Rémi, et al. "CryoMD: Extracting continuous conformational landscapes from cryo-EM single particle datasets using 3D-to-2D flexible fitting based on Molecular Dynamics simulation." Journal of Molecular Biology 435.9 (2023): 167951.](https://hal.science/hal-03929029/)

[2] [Vuillemot, Rémi, Isabelle Rouiller, and Slavica Jonić. "MDTOMO method for continuous conformational variability analysis in cryo electron subtomograms based on molecular dynamics simulations." Scientific reports 13.1 (2023): 10596.](https://cnrs.hal.science/hal-04147646/)
