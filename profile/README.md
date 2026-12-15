# 🧬 CryoMD

### High-performance C++/Qt Framework for Cryo-EM/ET Conformational Variability

Welcome to the CryoMD organization. CryoMD provides a standalone ecosystem for running, inspecting, and analyzing cryo-EM/ET data, specifically designed to replace legacy Python-based MDSPACE and MDTOMO workflows with a lighter, faster, and more ergonomic C++ implementation.

---

## 🚀 Project Overview

CryoMD is a high-performance computational framework for analyzing conformational variability in cryo-EM/ET studies. Built on a native C++ core, it provides a streamlined pipeline for applying the CryoMD method to cryo-EM/ET data. It is optimized for deployment on both local workstations and High-Performance Computing (HPC) clusters.

The core fitting methods, MDSPACE and MDTOMO, now require only OpenMM and OpenMMCryoMD, our custom OpenMM plugin, as their scientific runtime dependencies. The external dependencies are used for workflow preparation, including data import, preprocessing, topology generation, and normal-mode analysis.

### Core Capabilities

- End-to-End Workflow in an intuitive GUI interface.
- Multi-Format Support: Native import for XMIPP, RELION, and CryoSPARC.
- Advanced Modeling: Support for Martini, GO, and CHARMM force fields.
- Integrated Analysis: Built-in PCA space exploration and molecular visualization to reduce reliance on external tools.
- A dedicated HPC CLI runs OpenMM fitting on CPU or NVIDIA CUDA through Slurm.

---

## 🏗 Software Architecture

CryoMD is structured into three distinct layers to ensure flexibility and reusability:

| Layer           | Technology  | Purpose                                                                                  |
| --------------- | ----------- | ---------------------------------------------------------------------------------------- |
| Library         | C++         | Reusable components for data preparation, reconstruction, and MD setup and orchestration |
| GUI Application | Qt & VTK    | Interactive workflow management and visual inspection.                                   |
| HPC CLI         | C++ & Slurm | OpenMM fitting on cluster CPUs and NVIDIA GPUs.                                          |

---

## 🛠 Repository Map

Our development is split across several repositories to separate core logic from packaging and external forks.

![CryoMD repository map showing the OpenMM fitting runtime and workflow preparation tools](assets/orga_repo.svg)

### 📦 Public Repositories

- cryomd-external-rpms: Automation pipeline for building RPM packages targeting EL9 and EL10.
- cryomd-external-debs: Automation pipeline for building DEB packages targeting Debian-based systems.
- cryomd-external-appimage: Automation for portable AppImage releases of external dependencies.

### 🔒 Private Repositories

- CryoMD: The heart of the project. Contains the C++ library, Qt/VTK GUI, tests, and documentation.
- [OpenMMCryoMD](https://github.com/CryoMD/OpenMMCryoMD) is our custom OpenMM plugin for MDSPACE and MDTOMO fitting.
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
- MD: OpenMM.

### Fitting Runtime

CryoMD runs fitting directly through OpenMM and OpenMMCryoMD on CPU, OpenCL, or CUDA. Fitting starts from prepared inputs, including an OpenMM system.xml and a starting structure that can be interactively constructed in the GUI or loaded by the user.

### Workflow Preparation Tools

- RTB2 and ElNémo compute normal modes.
- SMOG2/OpenSMOG and Martinize2 generate topologies.
- XMIPP handles some cryo-EM/ET preprocessing and reconstruction.

---

## 📦 Deployment & Installation

We provide multiple distribution methods to ensure the software runs across various environments:

- Linux (Enterprise): RPM packages for EL9/EL10 (x86_64 & aarch64).
- Linux (Debian): DEB packages for Debian-based (x86_64 & aarch64).
- CryoMD AppImages for x86_64 and aarch64 include the OpenMM and OpenMMCryoMD runtime. External preparation tools are available as separate AppImages and can be used at runtime by system call by the CryoMD AppImage.
- All-in-one Makeself bundles include CryoMD, its fitting runtime, and the external preparation tools, with one bundle per Linux architecture (x86_64 and aarch64).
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

[1] [Vuillemot, Rémi, et al. “CryoMD: Extracting continuous conformational landscapes from cryo-EM single particle datasets using 3D-to-2D flexible fitting based on Molecular Dynamics simulation.” Journal of Molecular Biology 435.9 (2023): 167951.](https://hal.science/hal-03929029/)

[2] [Vuillemot, Rémi, Isabelle Rouiller, and Slavica Jonić. “MDTOMO method for continuous conformational variability analysis in cryo electron subtomograms based on molecular dynamics simulations.” Scientific reports 13.1 (2023): 10596.](https://cnrs.hal.science/hal-04147646/)
